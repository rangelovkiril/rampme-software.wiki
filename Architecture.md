# Architecture

**English** · [Български](Architecture-BG)

RampMe runs as two independently deployed apps that talk cross-origin. The frontend is a static site on Cloudflare's edge. The backend is a single container in a k3s cluster. There is no shared runtime and no server-side rendering anywhere.

## The two apps

The **frontend** (`frontend/`) is a Next.js app built with `output: 'export'`, so `next build` emits a folder of static HTML, JS, and CSS. It has no server: no middleware, no server actions, no runtime config fetch. The backend base URL is baked in at build time as `NEXT_PUBLIC_API_URL`. Because it is fully static, it is served directly from Cloudflare Pages rather than from a pod.

The **backend** (`backend/`) is a Bun + Elysia process exposing REST and Server-Sent Events. It decodes Sofia's GTFS static and GTFS-Realtime feeds, serves stops, routes, vehicles, and arrival predictions, and owns the ramp reservation lifecycle. It is the only part of the system that runs inside the cluster.

> [!NOTE]
> The frontend was placed on Pages precisely because it has no SSR. Once that was certain, running a Next.js pod added cost and a moving part with no benefit. The same edge that fronts the API also serves the site, so the whole public surface terminates at Cloudflare.

## How it is served

The browser loads `https://rampme.site` straight from Cloudflare Pages, and that static page then calls `https://api.rampme.site/...`. API requests reach the backend through the Cloudflare edge, a Cloudflare Tunnel, and Envoy Gateway inside the cluster. TLS terminates at the edge, so the cluster ingress is plain HTTP and there is no cert-manager.

> [!NOTE]
> That is the summary from the application's side. The authoritative cluster topology, the exact request path, the tunnel and account identifiers, and the GitOps delivery flow live in the [fleet wiki](https://github.com/rangelovkiril/fleet/wiki), which owns all infrastructure documentation.

## SSE and the timeout

Live vehicle positions and per-trip ETAs are pushed over Server-Sent Events, not polled. Two settings keep those long-lived streams alive across the edge.

The backend's `HTTPRoute` sets `timeouts.request: 0s`, which disables Envoy's default 15 second route timeout that would otherwise cut every stream at the 15 second mark. The backend also sends a `retry: 3000` hint and a heartbeat comment every 20 seconds, so Cloudflare's 100 second idle cutoff and the tunnel never reap a quiet stream. The frontend's `useSSE` hook reconnects with backoff if a stream closes, for example while the backend pod restarts.

## Delivery in one line

Backend images are built by CI and promoted to a `prod-<timestamp>` tag that Flux picks up and rolls out; the frontend build deploys straight to Pages. The pipelines are described in [CI/CD](CI-CD), and the Flux side in the [fleet wiki](https://github.com/rangelovkiril/fleet/wiki/Operations).
