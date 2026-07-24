# RampMe

**English** · [Български](Home-BG)

RampMe is a live public transport map for Sofia with one accessibility feature at its core: a rider near a stop reserves a wheelchair ramp, and an embedded hardware module on the vehicle deploys it over MQTT when the vehicle arrives.

The system spans three repositories:

- [`rampme-software`](https://github.com/rangelovkiril/rampme-software) holds both apps: `backend/` (Bun + Elysia REST/SSE API) and `frontend/` (Next.js, static export).
- [`fleet`](https://github.com/rangelovkiril/fleet) is the Flux GitOps repository for the k3s cluster that runs the backend.
- [`rampme-hardware`](https://github.com/rangelovkiril/rampme-hardware) is the ramp firmware: the Raspberry Pi controller on each vehicle. It speaks to the backend only through the [Ramp MQTT Protocol](Ramp-MQTT-Protocol).

> [!NOTE]
> Code layout and per-module rules are documented in `CLAUDE.md` at the repository root. This wiki does not duplicate that file. It covers the parts that live outside the code: architecture, operations, the threat model, and the hardware contract.

## Pages

- [Architecture](Architecture): how the two apps fit together and how the app is served
- [Threat Model](Threat-Model): why there is no login, and how abuse is contained
- [CI/CD](CI-CD): pipelines, branch flow, and the promotion gate
- [Ramp MQTT Protocol](Ramp-MQTT-Protocol): topics, payloads, and lifecycle for firmware
- [Contributing](Contributing): local setup and conventions
- [Operations](Operations): a short pointer; the full cluster runbook lives in the [fleet wiki](https://github.com/rangelovkiril/fleet/wiki)

> [!NOTE]
> Infrastructure and cluster operations are documented in the [fleet wiki](https://github.com/rangelovkiril/fleet/wiki), which owns that repository. This wiki stays focused on the application.

---

RampMe е жива карта на градския транспорт в София с една достъпностна функция в основата си: пътник близо до спирка резервира рампа за инвалидна количка, а вграден хардуерен модул във возилото я разгъва през MQTT при пристигане. Българската версия започва от [Начало](Home-BG).
