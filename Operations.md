# Operations

**English** · [Български](Operations-BG)

The backend runs in a k3s cluster that is managed entirely by the [`fleet`](https://github.com/rangelovkiril/fleet) GitOps repository. To keep responsibilities separated, all infrastructure and cluster operations documentation lives in the [fleet wiki](https://github.com/rangelovkiril/fleet/wiki), not here.

## What lives where

The [fleet wiki Operations runbook](https://github.com/rangelovkiril/fleet/wiki/Operations) covers the cluster and everything around it: the Hetzner k3s node and its manual setup, Flux and its GitHub App credentials, SOPS secret handling, the Cloudflare tunnel and Pages project, the backend runtime and image automation, and disaster recovery.

This wiki covers the application: [Architecture](Architecture), the [Threat Model](Threat-Model), [CI/CD](CI-CD) pipelines, the [Ramp MQTT Protocol](Ramp-MQTT-Protocol), and [Contributing](Contributing).

> [!NOTE]
> If a question is about the cluster, the tunnel, secrets, or recovery, it belongs in the fleet wiki. If it is about the code, the API, or the ramp lifecycle, it belongs here.
