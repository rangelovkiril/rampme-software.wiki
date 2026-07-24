# Операции

[English](Operations) · **Български**

Backend-ът работи в k3s клъстър, който се управлява изцяло от GitOps хранилището [`fleet`](https://github.com/rangelovkiril/fleet). За да останат отговорностите разделени, цялата документация за инфраструктурата и операциите по клъстъра се намира в [fleet wiki](https://github.com/rangelovkiril/fleet/wiki), не тук.

## Какво къде живее

[Operations runbook-ът в fleet wiki](https://github.com/rangelovkiril/fleet/wiki/Operations-BG) покрива клъстъра и всичко около него: Hetzner k3s node-а и ръчната му настройка, Flux и credential-ите на неговия GitHub App, боравенето със SOPS тайни, Cloudflare тунела и Pages проекта, backend runtime-а и image automation-а, и възстановяването при бедствие.

Това wiki покрива приложението: [Архитектура](Architecture-BG), [Модел на заплахите](Threat-Model-BG), [CI/CD](CI-CD-BG) пайплайните, [MQTT протокола за рампата](Ramp-MQTT-Protocol-BG) и [Приноси](Contributing-BG).

> [!NOTE]
> Ако въпросът е за клъстъра, тунела, тайните или възстановяването, той принадлежи в fleet wiki. Ако е за кода, API-то или жизнения цикъл на рампата, принадлежи тук.
