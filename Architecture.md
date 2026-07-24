# Architecture

**English** · [Български](Architecture-BG)

RampMe runs as two independently deployed apps that talk cross-origin. The frontend is a static site on Cloudflare's edge. The backend is a single container in a k3s cluster, reached through a Cloudflare Tunnel. There is no shared runtime and no server-side rendering anywhere.

## The two apps

The **frontend** (`frontend/`) is a Next.js app built with `output: 'export'`, so `next build` emits a folder of static HTML, JS, and CSS. It has no server: no middleware, no server actions, no runtime config fetch. The backend base URL is baked in at build time as `NEXT_PUBLIC_API_URL`. Because it is fully static, it is served directly from Cloudflare Pages rather than from a pod.

The **backend** (`backend/`) is a Bun + Elysia process exposing REST and Server-Sent Events. It decodes Sofia's GTFS static and GTFS-Realtime feeds, serves stops, routes, vehicles, and arrival predictions, and owns the ramp reservation lifecycle. It is the only part of the system that runs inside the cluster.

> [!NOTE]
> The frontend was placed on Pages precisely because it has no SSR. Once that was certain, running a Next.js pod added cost and a moving part with no benefit. The same edge that fronts the API also serves the site, so the whole public surface terminates at Cloudflare.

## Request path

A browser request for the API travels:

```
browser
  -> Cloudflare edge (TLS termination, WAF)
  -> Cloudflare Tunnel "fest-projects"
  -> cloudflared pod (cloudflared namespace)
  -> Envoy Gateway service eg-envoy (envoy-gateway-system, ClusterIP :80)
  -> HTTPRoute rampme-backend
  -> rampme-backend service :3000
```

The frontend takes a shorter path: the browser fetches `https://rampme.site` straight from Cloudflare Pages, and that page then calls `https://api.rampme.site/...` over the path above.

The tunnel has a single ingress route, `api.rampme.site`, pointing at `http://eg-envoy.envoy-gateway-system.svc.cluster.local:80`. The Gateway `eg` has one listener, `rampme-api`, on plain HTTP port 80.

> [!IMPORTANT]
> TLS is terminated at the Cloudflare edge, not in the cluster. That is why the Gateway listener is HTTP on port 80 and why there is no cert-manager: the WAF has to see plaintext to inspect requests anyway, so terminating TLS anywhere behind it would be redundant. The trust boundary is the edge.

> [!WARNING]
> The tunnel's ingress hostname mapping lives in the Cloudflare dashboard, not in the `fleet` repository. Reading only the YAML will not reveal that `api.rampme.site` routes to `eg-envoy`. See [Operations](Operations) for the exact tunnel and account identifiers.

## SSE and the timeout

Live vehicle positions and per-trip ETAs are pushed over Server-Sent Events, not polled. Two settings keep those long-lived streams alive across the edge:

The `HTTPRoute` sets `timeouts.request: 0s`, which disables Envoy's default 15 second route timeout that would otherwise cut every stream at the 15 second mark. The backend sends a `retry: 3000` hint and a heartbeat comment every 20 seconds, so Cloudflare's 100 second idle cutoff and the tunnel never reap a quiet stream.

## GitOps and delivery

The cluster is reconciled by Flux from the `fleet` repository. The dependency chain is `flux-system` (pointing at `clusters/hetzner`) then `infra-controllers`, then `infra-configs`, then `apps`. Envoy Gateway is installed as a HelmRelease; cloudflared and the RampMe backend are plain manifests.

Backend images are promoted by CI to a `prod-<timestamp>` tag. A Flux `ImagePolicy` selects the numerically highest `prod-*` tag, an `ImageUpdateAutomation` writes that tag back into `apps/rampme/backend/deployment.yaml` on `main`, and the next reconcile rolls the Deployment. The frontend never touches the cluster; its CI deploys straight to Pages. The full pipeline is described in [CI/CD](CI-CD).
