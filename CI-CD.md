# CI/CD

**English** · [Български](CI-CD-BG)

Delivery is split into three independent GitHub Actions workflows, one per app, plus Flux image automation for the backend and hw-sim. Each workflow only runs when its own app changes.

## What triggers a pipeline

All three workflows are path-filtered. `backend.yaml` runs only on changes under `backend/**` or to the workflow file itself; `frontend.yaml` and `hw-sim.yaml` follow the same pattern for their own directories. A documentation or infrastructure change does not rebuild or redeploy an app.

All three react to two events: a pull request runs the checks, and a push to `main` runs the checks and then deploys.

## Checks on every run

On every pull request and every push, the app is validated with Biome and the TypeScript compiler:

```
bunx biome check .
bunx tsc --noEmit
```

The frontend additionally runs `bun run build` so a broken static export fails the pipeline before deploy.

Each app's `bun test` step (backend's and hw-sim's `check` job, the frontend's `build` job) also runs with `--coverage --coverage-reporter=text` and `--reporter=junit --reporter-outfile=junit.xml`. Coverage is a job-log summary only, not a gating threshold (see the warning below on why). The JUnit file feeds a `mikepenz/action-junit-report` step, so a failing assertion is annotated inline on the PR diff instead of only showing up in the raw log. Biome's `suspicious/noFocusedTests`/`suspicious/noSkippedTests` rules are set to `"error"` in each app's `biome.json`, so the `bunx biome check .` step already in this same job rejects a committed `.only(`/`.skip(`, since `bun:test` has no built-in equivalent to Playwright's `forbidOnly`.

> [!WARNING]
> Test coverage is thin. The backend has a `bun:test` suite covering the realtime SSE transport, but not GTFS static/GTFS-RT decoding or the ramp reservation lifecycle. The frontend has an end-to-end Playwright suite plus a small `bun:test` unit suite covering only its API-base hostname resolution. `hw-sim` has its own `bun:test` suite covering the simulator end to end. For a system that actuates physical hardware, closing the remaining gaps (the ramp lifecycle in particular) is high-value work.

## Backend: build once, promote to production

On a push to `main`, after checks pass:

The **build-image** job (GitHub environment `staging`) builds the backend image once and pushes it under two tags: `sha-<commit>` and `stage-<timestamp>`.

The **promote** job (GitHub environment `production`) does not rebuild. It retags the exact `sha-<commit>` image as `prod-<timestamp>` with `docker buildx imagetools create`. The approval gate for production, if any, is configured on the GitHub `production` environment.

Flux then takes over on the cluster side. The `rampme-backend` ImagePolicy matches `^prod-(?P<ts>[0-9]+)$` and selects the numerically highest timestamp, so the tag format must stay sortable. The ImageUpdateAutomation writes the winning tag into `deployment.yaml`, and the next reconcile rolls the pod. That side is operated from the [fleet wiki](https://github.com/rangelovkiril/fleet/wiki/Operations).

> [!NOTE]
> Published as `ghcr.io/rangelovkiril/rampme-backend`. It was originally `hacktues12-backend`, a hackathon leftover whose GHCR package ownership stayed linked to the old starter repo rather than this one; renamed across the workflow, ImageRepository, and Deployment together (`hw-sim`'s image got the same treatment, see below).

The `stage-<timestamp>` tag was previously discarded; a second `rampme-backend-stage` `ImagePolicy` in `fleet` now watches it and rolls the isolated `backend-stage` deployment, the same way `rampme-backend`'s `ImagePolicy` does for production's `prod-<timestamp>` tags.

## hw-sim: build only

`hw-sim` has its own workflow, `.github/workflows/hw-sim.yaml`, mirroring the backend's `check` and `build-image` jobs but with no `promote` job: it never ships to production, only to the stage environment, so every `main` push that touches `hw-sim/**` builds and pushes `stage-<timestamp>` directly. Published as `ghcr.io/rangelovkiril/rampme-hw-sim`, renamed from the same hackathon-leftover `hacktues12-hw-sim` name as the backend image.

## Frontend: one artifact, every environment

The frontend build no longer bakes a backend URL into the static output. `frontend/lib/config.ts` resolves the API base from `window.location.hostname` at runtime instead, an explicit `NEXT_PUBLIC_API_URL` still wins if set, but CI leaves it unset, so the same build artifact is deployed unchanged everywhere.

On a push to `main`, that one artifact is deployed to Cloudflare Pages twice: first to the `staging` branch (GitHub environment `staging`, resolves to `api-stage.rampme.site` at runtime), then to the `main` branch (GitHub environment `production`, `https://rampme.site`, resolves to `api.rampme.site`). No rebuild happens between the two.

`deploy-staging` waits on both the `build` job and the `e2e` job, so a red or still-running Playwright suite blocks staging, and transitively production too (via `deploy-production`'s existing `needs: deploy-staging`). The `e2e` job caches Chromium's browser binaries (keyed on `frontend/bun.lock`'s hash, a proxy for the pinned Playwright version) so a cache hit skips the download, and `playwright.config.ts`'s `reporter` array includes the built-in `'github'` reporter, so a failing spec is annotated inline on the PR diff the same way JUnit does for the other suites. The uploaded `playwright-report/` artifact is self-contained: a failing test's trace is reachable straight from its `index.html`, no need to also fetch `test-results/`.

## Repository secrets

Two kinds of secret feed the pipelines, and they are not interchangeable.

`CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID` authenticate `wrangler pages deploy` and never reach the browser. They are ordinary deploy credentials.

`CARTO_API_KEY` is different. It is set as a repository secret and exposed to the frontend `build` job as `NEXT_PUBLIC_CARTO_API_KEY`, which Next.js inlines into the public bundle. Anyone can read it out of the shipped JavaScript, so it is not a secret in any meaningful sense. It lives in GitHub secrets so the value is configured in one place rather than committed, not because that hides it.

What actually protects the key is a domain restriction registered with Carto, which limits its use to this project's origins. Carto requires a domain at registration. That restriction is the control; the secret store is not.

The key authenticates basemap tile requests to `{s}.basemaps.cartocdn.com`, appended as a `?key=` query parameter to the `dark_all`/`light_all` `TileLayer` URLs in `frontend/components/Map.tsx`. Carto moved these endpoints behind a key, and unauthenticated requests fail.

The secret is only read by `frontend.yaml`'s `build` job, which is the single job that runs `bun run build`. Both Pages deploys upload that one artifact unchanged, so the key is baked in once per build. It is deliberately not a Cloudflare Pages project setting: Cloudflare never builds this project, it only receives the static output.

> [!IMPORTANT]
> This is an interim fix, not the intended end state. It leaves the map dependent at runtime on a third-party tile provider that can gate, rate-limit, or discontinue its free tier at any time, which is exactly what Carto just did. The durable fix is to drop the dependency entirely by self-hosting the basemap as PMTiles vector tiles on Cloudflare R2, tracked as the `self-hosted-basemap-tiles` proposal in `openspec/`. That is a future milestone with no schedule attached. Until it lands, treat the Carto key as load-bearing: if tiles stop rendering, check the key's status and its domain restriction in the Carto dashboard first.

## Branch flow in one line

Code changes open a pull request, where checks run. Merging to `main` builds, runs the e2e suite, and ships to staging, and after the production environment's gate, promotes the same build to production. Only app code moves the pipelines; docs and fleet changes do not.
