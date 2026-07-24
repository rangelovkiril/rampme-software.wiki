# CI/CD

**English** · [Български](CI-CD-BG)

Delivery is split into two independent GitHub Actions workflows, one per app, plus Flux image automation for the backend. Each workflow only runs when its own app changes.

## What triggers a pipeline

Both workflows are path-filtered. `backend.yaml` runs only on changes under `backend/**` or to the workflow file itself; `frontend.yaml` runs only on changes under `frontend/**` or its own file. A documentation or infrastructure change does not rebuild or redeploy an app.

Both react to two events: a pull request runs the checks, and a push to `main` runs the checks and then deploys.

## Checks on every run

On every pull request and every push, the app is validated with Biome and the TypeScript compiler:

```
bunx biome check .
bunx tsc --noEmit
```

The frontend additionally runs `bun run build` so a broken static export fails the pipeline before deploy.

> [!WARNING]
> There is no automated test suite yet. The "check" step is lint and type checking only; not a single unit or integration test exists in the repository. For a system that actuates physical hardware, adding tests around the ramp lifecycle and the GTFS time logic is high-value work. Until then, "green CI" means the code compiles and lints, nothing more.

## Backend: build once, promote to production

On a push to `main`, after checks pass:

The **build-image** job (GitHub environment `staging`) builds the backend image once and pushes it under two tags: `sha-<commit>` and `stage-<timestamp>`.

The **promote** job (GitHub environment `production`) does not rebuild. It retags the exact `sha-<commit>` image as `prod-<timestamp>` with `docker buildx imagetools create`. The approval gate for production, if any, is configured on the GitHub `production` environment.

Flux then takes over on the cluster side. The `rampme-backend` ImagePolicy matches `^prod-(?P<ts>[0-9]+)$` and selects the numerically highest timestamp, so the tag format must stay sortable. The ImageUpdateAutomation writes the winning tag into `deployment.yaml`, and the next reconcile rolls the pod. That side is operated from the [fleet wiki](https://github.com/rangelovkiril/fleet/wiki/Operations).

> [!NOTE]
> The image is named `ghcr.io/rangelovkiril/hacktues12-backend`, a leftover from the hackathon. Renaming it would touch the workflow, the ImageRepository, and the Deployment together; it is cosmetic and deferred.

## Frontend: one artifact, two environments

The frontend build bakes `NEXT_PUBLIC_API_URL=https://api.rampme.site` into the static output and uploads it as an artifact. Because there is a single backend, one artifact serves every environment.

On a push to `main`, that same artifact is deployed to Cloudflare Pages twice: first to the `staging` branch (GitHub environment `staging`), then to the `main` branch (GitHub environment `production`, `https://rampme.site`). No rebuild happens between the two.

## Branch flow in one line

Code changes open a pull request, where checks run. Merging to `main` builds and ships to staging, and after the production environment's gate, promotes the same build to production. Only app code moves the pipelines; docs and fleet changes do not.
