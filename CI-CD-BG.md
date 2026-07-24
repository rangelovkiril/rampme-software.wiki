# CI/CD

[English](CI-CD) · **Български**

Доставката е разделена на два независими GitHub Actions workflow-а, по един на приложение, плюс Flux image automation за backend-а. Всеки workflow се пуска само когато се промени собственото му приложение.

## Какво тригърва пайплайн

И двата workflow-а са филтрирани по път. `backend.yaml` се пуска само при промени под `backend/**` или на самия workflow файл; `frontend.yaml` се пуска само при промени под `frontend/**` или на собствения му файл. Промяна в документацията или инфраструктурата не пребилдва и не редеплойва приложение.

И двата реагират на две събития: pull request пуска проверките, а push към `main` пуска проверките и после деплойва.

## Проверки на всяко пускане

При всеки pull request и всеки push приложението се валидира с Biome и TypeScript компилатора:

```
bunx biome check .
bunx tsc --noEmit
```

Frontend-ът допълнително пуска `bun run build`, така че счупен статичен експорт проваля пайплайна преди деплой.

> [!WARNING]
> Все още няма автоматизирани тестове. Стъпката "check" е само lint и type проверка; в хранилището не съществува нито един unit или интеграционен тест. За система, която задвижва физически хардуер, добавянето на тестове около жизнения цикъл на рампата и GTFS time логиката е работа с висока стойност. Дотогава "зелен CI" значи, че кодът се компилира и минава lint, нищо повече.

## Backend: билдни веднъж, промотирай до продукция

При push към `main`, след като проверките минат:

Job-ът **build-image** (GitHub environment `staging`) билдва backend image-а веднъж и го публикува под два тага: `sha-<commit>` и `stage-<timestamp>`.

Job-ът **promote** (GitHub environment `production`) не пребилдва. Той претагва точния `sha-<commit>` image като `prod-<timestamp>` с `docker buildx imagetools create`. Approval gate-ът за продукция, ако има такъв, се конфигурира върху GitHub `production` environment-а.

После Flux поема откъм страната на клъстъра. `rampme-backend` ImagePolicy-то съвпада с `^prod-(?P<ts>[0-9]+)$` и избира числово най-високия timestamp, така че форматът на тага трябва да остане сортируем. ImageUpdateAutomation-ът записва печелившия таг в `deployment.yaml`, и следващият reconcile разкатва pod-а. Тази страна се оперира от [fleet wiki](https://github.com/rangelovkiril/fleet/wiki/Operations-BG).

> [!NOTE]
> Image-ът се казва `ghcr.io/rangelovkiril/hacktues12-backend`, остатък от хакатона. Преименуването му би засегнало едновременно workflow-а, ImageRepository-то и Deployment-а; козметично е и е отложено.

## Frontend: един артефакт, две среди

Frontend билдът вгражда `NEXT_PUBLIC_API_URL=https://api.rampme.site` в статичния изход и го качва като артефакт. Понеже има един backend, един артефакт обслужва всяка среда.

При push към `main` същият този артефакт се деплойва на Cloudflare Pages два пъти: първо на бранч `staging` (GitHub environment `staging`), после на бранч `main` (GitHub environment `production`, `https://rampme.site`). Между двете няма пребилдване.

## Поток на бранчовете накратко

Промените в кода отварят pull request, където се пускат проверките. Merge в `main` билдва и изпраща към staging, и след gate-а на production environment-а промотира същия билд до продукция. Само кодът на приложенията движи пайплайните; промени в документацията и fleet не го правят.
