# CI/CD

[English](CI-CD) · **Български**

Доставката е разделена на три независими GitHub Actions workflow-а, по един на приложение, плюс Flux image automation за backend-а и hw-sim. Всеки workflow се пуска само когато се промени собственото му приложение.

## Какво тригърва пайплайн

И трите workflow-а са филтрирани по път. `backend.yaml` се пуска само при промени под `backend/**` или на самия workflow файл; `frontend.yaml` и `hw-sim.yaml` следват същия модел за собствените си директории. Промяна в документацията или инфраструктурата не пребилдва и не редеплойва приложение.

И трите реагират на две събития: pull request пуска проверките, а push към `main` пуска проверките и после деплойва.

## Проверки на всяко пускане

При всеки pull request и всеки push приложението се валидира с Biome и TypeScript компилатора:

```
bunx biome check .
bunx tsc --noEmit
```

Frontend-ът допълнително пуска `bun run build`, така че счупен статичен експорт проваля пайплайна преди деплой.

> [!WARNING]
> Покритието с тестове е оскъдно. Backend-ът има `bun:test` пакет, покриващ realtime SSE транспорта, но не и GTFS static/GTFS-RT декодирането или жизнения цикъл на резервацията на рампата. Frontend-ът има end-to-end Playwright пакет плюс малък `bun:test` unit пакет, покриващ само hostname резолюцията на API базата. `hw-sim` има свой `bun:test` пакет, покриващ симулатора от край до край. За система, която задвижва физически хардуер, затварянето на оставащите пропуски (най-вече жизнения цикъл на рампата) е работа с висока стойност.

## Backend: билдни веднъж, промотирай до продукция

При push към `main`, след като проверките минат:

Job-ът **build-image** (GitHub environment `staging`) билдва backend image-а веднъж и го публикува под два тага: `sha-<commit>` и `stage-<timestamp>`.

Job-ът **promote** (GitHub environment `production`) не пребилдва. Той претагва точния `sha-<commit>` image като `prod-<timestamp>` с `docker buildx imagetools create`. Approval gate-ът за продукция, ако има такъв, се конфигурира върху GitHub `production` environment-а.

После Flux поема откъм страната на клъстъра. `rampme-backend` ImagePolicy-то съвпада с `^prod-(?P<ts>[0-9]+)$` и избира числово най-високия timestamp, така че форматът на тага трябва да остане сортируем. ImageUpdateAutomation-ът записва печелившия таг в `deployment.yaml`, и следващият reconcile разкатва pod-а. Тази страна се оперира от [fleet wiki](https://github.com/rangelovkiril/fleet/wiki/Operations-BG).

> [!NOTE]
> Image-ът се казва `ghcr.io/rangelovkiril/hacktues12-backend`, остатък от хакатона. Преименуването му би засегнало едновременно workflow-а, ImageRepository-то и Deployment-а; козметично е и е отложено.

Тагът `stage-<timestamp>` преди се изхвърляше; второ `rampme-backend-stage` ImagePolicy във `fleet` вече го следи и разкатва изолирания `backend-stage` деплоймънт, по същия начин, по който ImagePolicy-то на `rampme-backend` го прави за `prod-<timestamp>` таговете на продукцията.

## hw-sim: само билд

`hw-sim` има собствен workflow, `.github/workflows/hw-sim.yaml`, който огледалва `check` и `build-image` job-овете на backend-а, но без `promote` job: той никога не отива в продукция, само в staging средата, така че всеки push към `main`, засягащ `hw-sim/**`, билдва и публикува `stage-<timestamp>` директно.

## Frontend: един артефакт, всяка среда

Frontend билдът вече не вгражда backend URL в статичния изход. `frontend/lib/config.ts` резолвира API базата от `window.location.hostname` по време на изпълнение вместо това, изричен `NEXT_PUBLIC_API_URL` все още печели, ако е зададен, но CI-то го оставя незададен, така че един и същ build артефакт се деплойва непроменен навсякъде.

При push към `main` същият този артефакт се деплойва на Cloudflare Pages два пъти: първо на бранч `staging` (GitHub environment `staging`, резолвира до `api-stage.rampme.site` по време на изпълнение), после на бранч `main` (GitHub environment `production`, `https://rampme.site`, резолвира до `api.rampme.site`). Между двете няма пребилдване.

## Поток на бранчовете накратко

Промените в кода отварят pull request, където се пускат проверките. Merge в `main` билдва и изпраща към staging, и след gate-а на production environment-а промотира същия билд до продукция. Само кодът на приложенията движи пайплайните; промени в документацията и fleet не го правят.
