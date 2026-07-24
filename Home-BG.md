# RampMe

[English](Home) · **Български**

RampMe е жива карта на градския транспорт в София с една достъпностна функция в основата си: пътник близо до спирка резервира рампа за инвалидна количка, а вграден хардуерен модул във возилото я разгъва през MQTT при пристигане.

Системата обхваща три хранилища:

- [`rampme-software`](https://github.com/rangelovkiril/rampme-software) съдържа двете приложения: `backend/` (Bun + Elysia REST/SSE API) и `frontend/` (Next.js, статичен експорт).
- [`fleet`](https://github.com/rangelovkiril/fleet) е Flux GitOps хранилището за k3s клъстъра, който върти backend-а.
- [`rampme-hardware`](https://github.com/rangelovkiril/rampme-hardware) е firmware-ът на рампата: Raspberry Pi контролерът на всяко возило. Говори с backend-а единствено през [MQTT протокола за рампата](Ramp-MQTT-Protocol-BG).

> [!NOTE]
> Подредбата на кода и правилата за отделните модули са документирани в `CLAUDE.md` в корена на хранилището. Това wiki не дублира този файл. То покрива нещата, които живеят извън кода: архитектура, модел на заплахите и контракта с хардуера.

## Страници

- [Архитектура](Architecture-BG): как двете приложения се съчетават и как приложението се обслужва
- [Модел на заплахите](Threat-Model-BG): защо няма вход, и как се ограничават злоупотребите
- [CI/CD](CI-CD-BG): пайплайни, поток на бранчовете и gate-ът за промоция
- [MQTT протокол за рампата](Ramp-MQTT-Protocol-BG): топици, payload-и и жизнен цикъл за firmware
- [Приноси](Contributing-BG): локална настройка и конвенции
- [Операции](Operations-BG): кратък указател; пълният runbook за клъстъра е в [fleet wiki](https://github.com/rangelovkiril/fleet/wiki)

> [!NOTE]
> Инфраструктурата и операциите по клъстъра са документирани в [fleet wiki](https://github.com/rangelovkiril/fleet/wiki), което притежава онова хранилище. Това wiki остава фокусирано върху приложението.
