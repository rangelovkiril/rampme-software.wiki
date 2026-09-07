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

Стъпката `bun test` на всяко приложение (`check` job-а на backend-а и hw-sim, `build` job-а на frontend-а) също се пуска с `--coverage --coverage-reporter=text` и `--reporter=junit --reporter-outfile=junit.xml`. Покритието е само обобщение в job лога, не праг, който проваля билда (виж предупреждението по-долу защо). JUnit файлът захранва стъпка `mikepenz/action-junit-report`, така че провалено твърдение се анотира директно върху PR diff-а, вместо да се вижда само в суровия лог. Правилата на Biome `suspicious/noFocusedTests`/`suspicious/noSkippedTests` са зададени на `"error"` в `biome.json`-а на всяко приложение, така че вече съществуващата в същия job стъпка `bunx biome check .` отхвърля закоммитнат `.only(`/`.skip(`, тъй като `bun:test` няма вграден еквивалент на `forbidOnly` на Playwright.

> [!WARNING]
> Покритието с тестове е оскъдно. Backend-ът има `bun:test` пакет, покриващ realtime SSE транспорта, но не и GTFS static/GTFS-RT декодирането или жизнения цикъл на резервацията на рампата. Frontend-ът има end-to-end Playwright пакет плюс малък `bun:test` unit пакет, покриващ само hostname резолюцията на API базата. `hw-sim` има свой `bun:test` пакет, покриващ симулатора от край до край. За система, която задвижва физически хардуер, затварянето на оставащите пропуски (най-вече жизнения цикъл на рампата) е работа с висока стойност.

## Backend: билдни веднъж, промотирай до продукция

При push към `main`, след като проверките минат:

Job-ът **build-image** (GitHub environment `staging`) билдва backend image-а веднъж и го публикува под два тага: `sha-<commit>` и `stage-<timestamp>`.

Job-ът **promote** (GitHub environment `production`) не пребилдва. Той претагва точния `sha-<commit>` image като `prod-<timestamp>` с `docker buildx imagetools create`. Approval gate-ът за продукция, ако има такъв, се конфигурира върху GitHub `production` environment-а.

После Flux поема откъм страната на клъстъра. `rampme-backend` ImagePolicy-то съвпада с `^prod-(?P<ts>[0-9]+)$` и избира числово най-високия timestamp, така че форматът на тага трябва да остане сортируем. ImageUpdateAutomation-ът записва печелившия таг в `deployment.yaml`, и следващият reconcile разкатва pod-а. Тази страна се оперира от [fleet wiki](https://github.com/rangelovkiril/fleet/wiki/Operations-BG).

> [!NOTE]
> Публикуван е като `ghcr.io/rangelovkiril/rampme-backend`. Първоначално се казваше `hacktues12-backend`, остатък от хакатона, чийто GHCR package ownership остана вързан към старото starter repo, а не към това; преименуван едновременно в workflow-а, ImageRepository-то и Deployment-а (image-ът на `hw-sim` мина през същото, виж по-долу).

Тагът `stage-<timestamp>` преди се изхвърляше; второ `rampme-backend-stage` ImagePolicy във `fleet` вече го следи и разкатва изолирания `backend-stage` деплоймънт, по същия начин, по който ImagePolicy-то на `rampme-backend` го прави за `prod-<timestamp>` таговете на продукцията.

## hw-sim: само билд

`hw-sim` има собствен workflow, `.github/workflows/hw-sim.yaml`, който огледалва `check` и `build-image` job-овете на backend-а, но без `promote` job: той никога не отива в продукция, само в staging средата, така че всеки push към `main`, засягащ `hw-sim/**`, билдва и публикува `stage-<timestamp>` директно. Публикуван е като `ghcr.io/rangelovkiril/rampme-hw-sim`, преименуван от същото хакатонско `hacktues12-hw-sim` име като backend image-а.

## Frontend: един артефакт, всяка среда

Frontend билдът вече не вгражда backend URL в статичния изход. `frontend/lib/config.ts` резолвира API базата от `window.location.hostname` по време на изпълнение вместо това, изричен `NEXT_PUBLIC_API_URL` все още печели, ако е зададен, но CI-то го оставя незададен, така че един и същ build артефакт се деплойва непроменен навсякъде.

При push към `main` същият този артефакт се деплойва на Cloudflare Pages два пъти: първо на бранч `staging` (GitHub environment `staging`, резолвира до `api-stage.rampme.site` по време на изпълнение), после на бранч `main` (GitHub environment `production`, `https://rampme.site`, резолвира до `api.rampme.site`). Между двете няма пребилдване.

`deploy-staging` чака както `build` job-а, така и `e2e` job-а, така че червен или все още пускащ се Playwright пакет блокира staging, и транзитивно продукцията също (чрез вече съществуващия `needs: deploy-staging` на `deploy-production`). `e2e` job-ът кешира браузър бинарите на Chromium (ключ по хеша на `frontend/bun.lock`, proxy за закачената версия на Playwright), така че кеш хит прескача сваляното, а масивът `reporter` в `playwright.config.ts` включва вградения `'github'` reporter, така че провален spec се анотира директно върху PR diff-а по същия начин, по който JUnit-ът го прави за другите пакети. Качения `playwright-report/` артефакт е самодостатъчен: трейсът на провален тест е достижим директно от неговия `index.html`, без да е нужно да се тегли и `test-results/`.

## Секрети на хранилището

Два вида секрети захранват пайплайните и те не са взаимозаменяеми.

`CLOUDFLARE_API_TOKEN` и `CLOUDFLARE_ACCOUNT_ID` автентикират `wrangler pages deploy` и никога не стигат до браузъра. Те са обикновени деплой креденшъли.

`CARTO_API_KEY` е различен. Задава се като секрет на хранилището и се подава на frontend `build` job-а като `NEXT_PUBLIC_CARTO_API_KEY`, който Next.js вгражда в публичния бъндъл. Всеки може да го прочете от доставения JavaScript, така че той не е секрет в никакъв смислен смисъл. Стои в GitHub секретите, за да е стойността конфигурирана на едно място вместо записана в кода, а не защото това я скрива.

Това, което реално пази ключа, е ограничение по домейн, регистрирано в Carto, което свежда употребата му до произходите на този проект. Carto изисква домейн при регистрация. Това ограничение е контролът, не хранилището на секрети.

Ключът автентикира заявките за плочки на базовата карта към `{s}.basemaps.cartocdn.com`, добавен като `?key=` query параметър към `dark_all`/`light_all` `TileLayer` URL-ите в `frontend/components/Map.tsx`. Carto премести тези endpoint-и зад ключ и неавтентикираните заявки се провалят.

Секретът се чете само от `build` job-а на `frontend.yaml`, който е единственият job, пускащ `bun run build`. И двата Pages деплоя качват този един артефакт непроменен, така че ключът се вгражда веднъж на билд. Нарочно не е настройка на Cloudflare Pages проекта: Cloudflare никога не билдва този проект, а само получава статичния изход.

> [!IMPORTANT]
> Това е временно решение, не желаното крайно състояние. То оставя картата зависима по време на изпълнение от външен доставчик на плочки, който може да ограничи, лимитира или прекрати безплатния си слой по всяко време, което е точно това, което Carto направи. Трайното решение е зависимостта да отпадне изцяло чрез самостоятелно хостване на базовата карта като PMTiles векторни плочки на Cloudflare R2, проследено като предложението `self-hosted-basemap-tiles` в `openspec/`. Това е бъдещ етап без закачен срок. Докато не бъде реализирано, ключът на Carto се третира като носещ: ако плочките спрат да се рендерират, първо се проверяват статусът му и ограничението по домейн в таблото на Carto.

## Поток на бранчовете накратко

Промените в кода отварят pull request, където се пускат проверките. Merge в `main` билдва, пуска e2e пакета и изпраща към staging, и след gate-а на production environment-а промотира същия билд до продукция. Само кодът на приложенията движи пайплайните; промени в документацията и fleet не го правят.
