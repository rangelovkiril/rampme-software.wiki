# Threat Model

**English** · [Български](Threat-Model-BG)

RampMe actuates physical hardware on public vehicles. That shapes the whole security posture, so this page states the reasoning explicitly rather than leaving it in one person's head.

## What is actually at risk

Nobody profits from compromising RampMe. There is no money, no data worth stealing, no account to take over. The real risk is different: a bad actor could use the ramp to sabotage public transport, by triggering deployments that delay vehicles or annoy drivers and passengers.

So the goal is not to stop theft or fraud. The goal is to keep the cost of abuse higher than the payoff, which for a griefer is only nuisance value.

## Why there is no login

The obvious question is why the app has no authentication. The answer is accessibility. The primary users are people with mobility impairments, including elderly riders, and forcing them through a registration or login flow before they can call a ramp defeats the purpose of the product. A ramp request has to be one tap.

> [!NOTE]
> Removing the login does not remove the defenses. It moves them off the critical path, so the person who needs a ramp is never blocked, while abuse is still contained by the layers below.

## Current containment

Two mechanisms are live today.

**A Web Application Firewall at the edge.** Because Cloudflare terminates TLS and sees every request in plaintext, it is the natural place to rate-limit and block abusive traffic before it ever reaches the backend. Cloudflare also has its own incentive to keep this data flowing and clean, since abusive-traffic patterns are useful to them, which aligns their interest with ours.

**A hard cap of two concurrent reservations per session.** The backend rejects a third active reservation for the same session id (`MAX_ACTIVE = 2` in `backend/src/db/ramp.ts`). One person cannot fan out a flood of simultaneous ramp requests.

> [!WARNING]
> The WAF is in place but currently has effectively no custom rules. Writing the rate-limit and abuse rules is open work, and until it is done the edge is not yet doing its share of the containment. This is the most important near-term security task.

## Planned containment

The intended next layer is an escalating penalty applied from the driver side, carried over MQTT rather than in the HTTP API. A user may pull a ramp once out of curiosity with no consequence. Repeated abuse escalates: blocked for minutes, then hours, then a day, and finally a permanent ban. This exponential backoff is designed but not yet implemented.

> [!NOTE]
> Keep the distinction clear when reading the code: the two-reservation cap and the WAF exist now; the exponential backoff and ban ladder are planned. Do not assume the backoff is protecting anything yet.

## Trust boundary

The trust boundary is the Cloudflare edge. TLS ends there, the WAF inspects there, and everything behind it (the tunnel, Envoy, the backend) is reached only through that single controlled path. The backend itself trusts its callers, which is exactly why the edge has to do the filtering.
