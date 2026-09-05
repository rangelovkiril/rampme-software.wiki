# Threat Model

**English** · [Български](Threat-Model-BG)

RampMe actuates physical hardware on public vehicles. That shapes the whole security posture, so this page states the reasoning explicitly rather than leaving it in one person's head.

## What is actually at risk

Nobody profits from compromising RampMe. There is no money, no data worth stealing, no account to take over. The real risk is different: a bad actor could use the ramp to sabotage public transport, by triggering deployments that delay vehicles or annoy drivers and passengers. Two concrete shapes of this are worth naming rather than leaving implicit:

- **Fleet-wide spray**: reservation targets (`vehicle_id`, `stop_id`) come from public GTFS data, so a single scripted actor can create a reservation against every active vehicle in the city at once, not just one. [`waf-abuse-containment`](https://github.com/rangelovkiril/rampme-software/tree/main/openspec/changes/waf-abuse-containment)'s design accepts a distributed (many-IP) version of this as a residual risk for now; a single-actor version is what the WAF rate limit targets directly.
- **Mechanical wear via route pre-staging**: nothing today stops a script from reserving at every stop along one vehicle's route in advance. The proximity checker then triggers a deploy at every one of those stops, all day, wearing one physical actuator, without the requests ever looking abnormal in isolation — see [rampme-software#83](https://github.com/rangelovkiril/rampme-software/issues/83).

So the goal is not to stop theft or fraud. The goal is to keep the cost of abuse higher than the payoff, which for a griefer is only nuisance value.

## Why there is no login

The obvious question is why the app has no authentication. The answer is accessibility. The primary users are people with mobility impairments, including elderly riders, and forcing them through a registration or login flow before they can call a ramp defeats the purpose of the product. A ramp request has to be one tap.

> [!NOTE]
> Removing the login does not remove the defenses. It moves them off the critical path, so the person who needs a ramp is never blocked, while abuse is still contained by the layers below.

## The adversary this is designed against

Every containment decision below is measured against the same, explicitly bounded adversary: an opportunistic griefer, someone with `curl`, browser devtools, or a basic script, motivated by curiosity or nuisance value. Not an organized or well-resourced attacker (a botnet operator, a professional fraud ring). This is a stated assumption, not an absolute limit — an unbounded "defend against anyone" model makes every control look insufficient by construction (a distributed swarm defeats per-IP rate limiting; a real browser defeats bot scoring), which stalls prioritization instead of guiding it. If the product ever starts handling money or personal data, or a real incident shows a differently-resourced attacker is actually showing up, this assumption is what to revisit first.

## Which layer a containment control belongs to

A recurring question is whether a given control belongs at the Cloudflare edge or in the backend's own logic. The test:

- **Delegate to the edge** when a wrong decision there is cheap to recover from (a false rejection is retriable, not physically consequential) *and* Cloudflare structurally sees more than RampMe's own traffic ever could (cross-customer bot/IP-reputation signal). Rate limiting and bot scoring both qualify.
- **Keep in backend logic** when a control needs state the edge cannot have (which vehicle is mid-deploy, how many reservations a session already holds), or when a wrong decision has a physical consequence. The two-reservation cap and the single-flight deploy guard below both qualify.

## Current containment

Four mechanisms are live today:

**A two-reservation cap per session is a UX safety net, not abuse containment.** The backend rejects a third active reservation for the same session id (`MAX_ACTIVE = 2` in `backend/src/db/ramp.ts`). This protects a legitimate rider from accidentally stacking reservations across a double-tap or a reload, nothing more — the session id is generated entirely client-side (`crypto.randomUUID()`, no server issuance, no signature), so a scripted client can mint a fresh one per request for free and never touch this cap. Treat it as a UX guard, not a line of defense against an attacker.

**A per-vehicle single-flight deploy guard already exists.** `isDeployInFlight` in `backend/src/services/ramp/bridge.ts` means the proximity checker triggers at most one `deploy` command per vehicle at a time, regardless of how many pending reservations (real or fabricated across many session ids) are stacked against it. Flooding one vehicle with fake reservations does not multiply into repeated physical actuations on that vehicle — it collapses to one.

**A per-IP rate limit at the edge**, per the delegation test above. 5 requests per 10 seconds, combined, on `POST /ramp/reserve` and `DELETE /ramp/reserve/:id`, covering both `api.rampme.site` and `api-stage.rampme.site` — the account's plan tier only allows one rule per rate-limiting phase and a 10-second window, tighter constraints than originally designed for (20/60s) but confirmed working live against production. See the [fleet wiki](https://github.com/rangelovkiril/fleet/wiki/Operations) for the exact configuration.

**Bot Fight Mode at the edge**, zone-wide. Enabled by hand in the Cloudflare dashboard rather than through `tofu` — the API for this specific product returned an authentication error even with the correct token scope, which reads as a Free-plan entitlement gate rather than a permission problem. No per-route scoping is available at this plan (Super Bot Fight Mode, which has it, needs Pro — tracked as a deferred upgrade in [fleet#17](https://github.com/rangelovkiril/fleet/issues/17)), so it applies identically to the ramp reservation routes and the read-only map routes. Verified live: normal reservation create/cancel and map traffic both pass through unaffected; whether it actually deters a scripted abuser is unconfirmed, since Bot Fight Mode's trigger conditions are an opaque Cloudflare implementation detail (consistent with the delegation test's acknowledged trade-off).

## Planned containment

The intended next layer is an escalating penalty applied from the driver side, carried over MQTT rather than in the HTTP API. A user may pull a ramp once out of curiosity with no consequence. Repeated abuse escalates: blocked for minutes, then hours, then a day, and finally a permanent ban. This exponential backoff is designed but not yet implemented ([rampme-software#40](https://github.com/rangelovkiril/rampme-software/issues/40)).

> [!NOTE]
> Keep the distinction clear when reading the code: the two-reservation cap, the single-flight deploy guard, the WAF rate limit, and Bot Fight Mode all exist now; the exponential backoff/ban ladder is planned. Do not assume the backoff is protecting anything yet.

## Trust boundaries

There are two, not one.

**The Cloudflare edge** is the boundary for the HTTP/SSE API. TLS ends there, the WAF inspects there, and everything behind it (the tunnel, Envoy, the backend) is reached only through that single controlled path. The backend itself trusts its callers, which is exactly why the edge has to do the filtering.

**The MQTT/physical hardware path is a second, distinct boundary the edge has no visibility into at all.** Every ramp hardware unit today authenticates to the broker with the same shared credential the backend uses (`MQTT_USERNAME`/`MQTT_PASSWORD`), with no per-device ACL restricting a client to its own vehicle's topics. A credential extracted from a physically-accessible Raspberry Pi module (bolted to a public vehicle) could today publish or subscribe on any vehicle's topics, entirely bypassing the Cloudflare edge, the WAF, and the HTTP API, since it never goes through any of them. This is deliberately low-urgency right now: there is exactly one physical hardware unit in the system, so the blast radius of a compromised credential is already "the one vehicle that exists" whether or not an ACL is in place. See [fleet#10](https://github.com/rangelovkiril/fleet/issues/10).

## Known gaps, deliberately deferred

None of these are being closed right now. Recorded here so "why not defend against X" has a standing answer instead of silence:

- **Per-device MQTT ACLs** ([fleet#10](https://github.com/rangelovkiril/fleet/issues/10)) — blast radius is already "one vehicle" today; worth the setup cost once the fleet grows past one device, not before.
- **Super Bot Fight Mode / per-route bot scoping** ([fleet#17](https://github.com/rangelovkiril/fleet/issues/17)) — needs a Cloudflare Pro upgrade, not purchased; today's Bot Fight Mode is zone-wide with no way to exempt any route.
- **Exponential backoff / ban ladder** ([rampme-software#40](https://github.com/rangelovkiril/rampme-software/issues/40)) — designed, not implemented; the only planned mechanism that reaches the mechanical-wear risk above.
- **Server-side rate limiting / IP-scoped standing cap** ([rampme-software#41](https://github.com/rangelovkiril/rampme-software/issues/41)) — defense-in-depth behind the WAF; also the fix for a patient attacker who rotates session ids slowly enough to stay under any time-windowed rate limit.
- **Pattern-based abuse detection** ([rampme-software#83](https://github.com/rangelovkiril/rampme-software/issues/83)) — bigger investment than rate limiting/bot mitigation; needed to catch a low-volume pattern (route pre-staging) that never trips a volume-based control.
- **Driver-side feedback view** ([rampme-software#84](https://github.com/rangelovkiril/rampme-software/issues/84)) — a human signal (driver-reported no-show/false-trigger) that neither the WAF nor the rider app can produce on their own, feeding future pattern-detection work.
