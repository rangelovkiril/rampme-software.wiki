# Contributing

**English** · [Български](Contributing-BG)

This page gets a new contributor from clone to a running local stack, and points at the conventions the codebase already follows.

## Prerequisites

The only requirement is [Bun](https://bun.sh) (v1.0 or newer). Both apps use it for install, scripts, and runtime. No Node, no separate package manager.

## Running locally

The backend and frontend run as two processes. The frontend proxies `/api/*` to the backend in development, so no cross-origin setup is needed locally.

```
# backend, port 3000
cd backend
bun install
bun run dev

# frontend, in a second terminal
cd frontend
bun install
bun run dev
```

The backend starts without a broker: with no `MQTT_URL` set it logs that MQTT is skipped and serves everything except the hardware path. To exercise the ramp lifecycle without physical hardware, point `MQTT_URL` at [`hw-sim`](Ramp-MQTT-Protocol#testing-without-hardware) instead, a standalone app in the same repo that runs as its own process alongside the backend and frontend.

## Before you push

Both apps expose the same check, which is exactly what CI runs on a pull request:

```
bun run check   # biome + tsc
```

A pull request that fails `bun run check` will fail CI. There is no automated test suite to run yet.

## Where things go

The codebase has clear placement rules, and reviews hold to them. The authoritative description is `CLAUDE.md` at the repository root; the essentials are:

Route handlers stay thin: parse, validate, call a service, return. Business logic lives in `services/`, as pure-ish functions that take data and return results. Shared GTFS and GTFS-Realtime types live in `backend/src/gtfs/types.ts`, and time handling lives in `backend/src/gtfs/time.ts`, never inlined. Every request and response shape is defined once as a TypeBox model in `backend/src/schemas/`, and its TypeScript type is derived from that model rather than written a second time. On the frontend, Leaflet layers manipulate the map through refs and render no DOM, and API calls go through the Elysia Eden client in `frontend/lib/api.ts`, which derives its types from those same backend models. `apiPath()` remains only for `EventSource`, which Eden does not cover.

> [!NOTE]
> `CLAUDE.md` is the single source of truth for code layout and module rules. This wiki intentionally does not repeat it; when in doubt about where code belongs, read that file.

## Commits and branches

Commit messages follow the Conventional Commits style already visible in the history, for example `feat(backend): ...`, `fix(frontend): ...`, `refactor: ...`. Work happens on a branch and lands on `main` through a pull request, which is where checks run. A merge to `main` triggers deployment; see [CI/CD](CI-CD).
