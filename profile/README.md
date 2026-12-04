# stit-core

Открытые шаблоны и стандарт разработки stit: как вести продукт от стратегии до кода и выкатки
вместе с ИИ-агентами (Claude Code, Codex, Antigravity). Здесь корень проекта, стратегия бизнеса и
проектирование продукта, инфраструктура, бэкенд на Go, SPA и индексируемый сайт, мобильное
приложение, Telegram-бот и библиотеки к ним. В каждом шаблоне — готовая обвязка: стандарты, скиллы,
тесты, гейты и релиз. Вы пишете домены, а не каркас.

> Open project templates and a development standard by stit. One project is one folder, started
> from the root template, with a root `CLAUDE.md` / `AGENTS.md`; strategy and design come first, in a recommended
> order from the product and the mockup to domains, services and code; agents (Claude Code, Codex, Antigravity) work in every
> repository through its own skills and gates. You take a template once and grow it as your own,
> while project experience flows back into the templates, each with its own version and roadmap.
> Our own app on this standard, [stit-core-app](https://github.com/stit-core-app), is one workspace
> for the maps of stit methods; its first method (Experience Process Mapping / XPM) is live (`v0.1.6`). These repositories are a read-only mirror of our
> private Gitea; the docs are in Russian. Work in progress.

## Подход

- **Сначала проект продуман, потом код.** В репозитории стратегии по порядку проектируются продукт
  и дизайн-система, интерфейс по Карте реализации историй, экраны и макет, FSD-карта, домены,
  сервисы и инфраструктура; бизнес, рынок, гипотезы и процессы — до продукта, по желанию. Порядок —
  рекомендация: начать можно с любого места. Это источник истины: репозитории кода читают его, а
  не придумывают своё.
- **Проект — одна папка.** Все репозитории проекта лежат в одной папке, а в её корне — `CLAUDE.md`
  (и симлинк `AGENTS.md`), карта проекта: что где лежит, как проект развивается, как в нём работать.
  Работа ведётся из корня одной сессией агента (Claude Code, Codex или Antigravity).
- **Работа — через скиллы.** У каждого репозитория свои скиллы: входы, проектирование
  слоёв, аудиты, планы, заготовки кода, релиз. Агент работает ими и гейтами репозитория, а не
  правит файлы в обход.
- **Система улучшает себя.** Опыт проектов возвращается в шаблоны и в сам стандарт: где скилл
  повёл не туда или процесс помешал, агент записывает это в бэклог шаблона, взятые записи
  становятся пунктами его роадмапа, а сделанное выходит новой версией. У каждого шаблона — своя
  версия и роадмап.
- **Берите один раз и растите под себя.** Шаблон — направление и фундамент, а не зависимость: форк
  становится вашим проектом, вы растёте вместе с ним и выковываете его под свои задачи.
  `/de-template` убирает из форка шаблонную мету, а из новых версий шаблона вы забираете только то,
  что нужно. Шаблоны открыты под Apache-2.0.

## Статус

Стандарт и шаблоны ещё в разработке. Обвязка доделана не во всех репозиториях, скиллы и
воркфлоу агентов готовы частично, версия и роадмап есть ещё не у каждого шаблона, SPA-шаблон — в
полуготовом состоянии, а мобильный ещё ни разу не тестировался и в разработке. Работы впереди
много: что-то уже готово, что-то сделано наполовину.

В планах — шаблон инфраструктуры на Kubernetes в дополнение к docker-compose: один шаблон и для
k3s на своих серверах, и для готового кластера — облачного или вашего.

## Как этим пользоваться

Шаблоны — не набор отдельных заготовок, а одна система. Проект — это одна папка: в ней лежат
форки шаблонов, а в её корне — `CLAUDE.md`, карта проекта, по которой Claude Code ведёт всю работу.
Правильный путь такой:

1. **Папка проекта.** Заведите корень проекта `~/git/<org>/` из шаблона корня `harness-template` —
   «Use this template» или копией шаблона. Это небольшой репозиторий `<org>/harness`: `CLAUDE.md` —
   карта проекта (что где лежит, как проект развивается, как в нём работать), `.claude/settings.json`
   — общие запреты для сессии, скиллы `/init-root` (завести корень, организацию, профили и форки
   шаблонов), `/root-status` (срез по всем репозиториям) и `/plan-fact` (сроки задач: план и факт),
   `local/` — локальные черновики, выгрузки и логи, которые не хранятся в git. Push в шаблон закрыт —
   у корня и у каждого форка:
   `git remote set-url --push template no_push`. Устройство и образцы файлов — в
   [`project-root.md`](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/project-root.md).
2. **Сначала стратегия и проектирование.** Склонируйте [business-strategy-template](https://github.com/stit-core/business-strategy-template)
   с историей в папку `strategy/` проекта: её репозиторий — `<org>/strategy`, remote `template` —
   шаблон, новые версии которого приходят слиянием его тега. Продумайте в ней проект до кода по
   порядку: материалы заказчика и, по желанию, бизнес, рынок, гипотезы и процессы → продукт и
   набросок дизайн-системы → интерфейс по Карте реализации историй → экраны и макет (у сайта —
   страницы и облик) → FSD-карта → домены, сервисы и инфраструктура. Это источник истины для
   остальных репозиториев — они его читают.
3. **Структура репозиториев.** Решите, какие репозитории нужны проекту: инфра, бэкенд, фронтенд,
   сайт, бот, мобилка. Карта всех репозиториев и контракты между ними —
   в [`ecosystem.md`](https://github.com/stit-core/project-infra-template-compose/blob/main/docs/reference/ecosystem.md).
4. **Реализация.** Форкните нужные шаблоны кода в свою организацию — как в README каждого,
   склонируйте форки в папку проекта и впишите их в корневой `CLAUDE.md`; по шагам ведёт
   `/init-root`.
5. **Работа — из корня проекта.** Запускайте `claude` в `~/git/<org>/`, а не в отдельном
   репозитории. Корневой `CLAUDE.md` ведёт сессию по всем репозиториям, а в каждом из них она
   работает его скиллами: в стратегии — `/entrypoint` и скиллами слоёв, в инфре — `/init-project`,
   `/plan` и выкаткой `make bump`, в коде — `/smartdev`, `/scaffold`, `/release`. Скиллы
   репозитория появляются в сессии, когда она открыла его файлы, — начните задачу словами, и агент
   сам откроет нужный репозиторий.

```
~/git/<org>/                       корень проекта из harness-template — отсюда ведётся вся работа
├─ CLAUDE.md · AGENTS.md           карта проекта: что где, как он развивается, как работать
├─ .claude/ · .agents/             общие запреты сессии, скиллы /init-root, /root-status, /plan-fact
├─ local/                          локальные черновики, выгрузки, логи — не в git
├─ strategy/                       стратегия и проектирование — первым; остальные его читают
├─ infra/                          серверы, выкатка, программы сквозных задач
├─ backend/ frontend/ site/ bot/   код; образы выкатываются через infra
└─ mobile/                         приложение; релиз — в магазины
```

Начало нового проекта (`acme` — ваша организация):

```bash
git clone --no-tags -o template https://github.com/stit-core/harness-template.git ~/git/acme
cd ~/git/acme && git remote set-url --push template no_push   # корень проекта; в шаблон не пушат
claude        # /init-root: карта, организация, профили, strategy/ — клон шаблона с историей
```

## Шаблоны

| Репозиторий | Папка в проекте | Что это |
|---|---|---|
| **Корень проекта** | | |
| `harness-template` | `~/git/<org>/` | Корень проекта: карта `CLAUDE.md`, общие запреты для сессии, скиллы `/init-root`, `/root-status` и `/plan-fact`; отсюда ведётся вся работа |
| **Стратегия и проектирование** | | |
| [business-strategy-template](https://github.com/stit-core/business-strategy-template) | `strategy/` | Бизнес, рынок и стейкхолдеры → SWOT → Карта гипотез → Карта процесса-опыта — по желанию; продукт и дизайн-система → интерфейс по Карте реализации историй → экраны или страницы сайта → макет → FSD-карта → домены и сервисы; ИТ-периметр бизнеса |
| **Инфраструктура** | | |
| [project-infra-template-compose](https://github.com/stit-core/project-infra-template-compose) | `infra/` | VPS одним docker-compose стеком, выкатка, программы сквозных задач; канон экосистемы и корня проекта |
| **Код** | | |
| [go-backend-template](https://github.com/stit-core/go-backend-template) | `backend/` | Go HTTP-бэкенд: huma/v2, chi, pgx/v5, sqlc, uber/fx поверх `golibinfra` |
| [spa-frontend-template](https://github.com/stit-core/spa-frontend-template) | `frontend/` | Кабинет на React SPA: Vite, TypeScript, React 19, TanStack, Feature-Sliced Design, mock-режим |
| [seo-frontend-template](https://github.com/stit-core/seo-frontend-template) | `site/` | Индексируемый сайт на Astro 7: static-first, SEO-слой, FSD, один Docker-образ |
| [telegram-bot-template](https://github.com/stit-core/telegram-bot-template) | `bot/` | Telegram-бот на aiogram 3 и aiogram-dialog поверх `pylibinfra[tgbotkit]` |
| [mobile-template](https://github.com/stit-core/mobile-template) | `mobile/` | Android + iOS: Kotlin Multiplatform-ядро, Jetpack Compose и SwiftUI. В разработке, ещё не тестировался |
| **Библиотеки** — подключаются зависимостью | | |
| [golibinfra](https://github.com/stit-core/golibinfra) | — | Инфраструктурные Go-киты с OpenTelemetry: auth, БД, messaging, кэш, аудит, storage, AI-клиент |
| [pylibinfra](https://github.com/stit-core/pylibinfra) | — | Инфраструктурные Python-киты на dishka с OpenTelemetry, включая Telegram-бот |

Как форкнуть и запустить конкретный шаблон, написано в его README.

## stit-core-app

По этому стандарту мы делаем своё приложение — [stit-core-app](https://github.com/stit-core-app):
один кабинет для карт и анализов методов stit — Карты процесса-опыта, Карты реализации историй,
Карты гипотез и LinkedSWOT. Первый метод — Карта процесса-опыта — уже выпущен (кабинет, бэкенд,
локальная и серверная инфра, встроенные примеры); остальные методы добавляются по его образцу.

## Давайте развивать вместе

Пользуетесь шаблонами, дорабатываете их или собрали на них классный кейс — расскажите нам.
Присылайте кейсы, идеи и пулл-реквесты: так мы вместе развиваем шаблоны и сам стандарт и
собираем вокруг него сообщество.

- **Пулл-реквесты** открывайте здесь, на GitHub. Мы переносим изменения в основной репозиторий,
  и они возвращаются сюда вместе с зеркалом.
- **Баги и вопросы** — в Issues нужного репозитория.
- **Связь** — Telegram [@gommgo](https://t.me/gommgo).

## Это зеркало

Разработка идёт в нашем приватном Gitea (`git.stit.tech`), а сюда репозитории зеркалируются как
есть, с теми же коммитами, ветками и тегами.

## Сборка вне нашей инфраструктуры

Шаблоны ссылаются на библиотеки по путям `git.stit.tech/stit-core/…`, а этот хост снаружи
закрыт. Подключите вместо него зеркала с GitHub.

Go — версию берите из `require` в `go.mod`:

```bash
go mod edit -replace git.stit.tech/stit-core/golibinfra=github.com/stit-core/golibinfra@v1.9.0
go mod tidy
```

Python — источник `pylibinfra` в `[tool.uv.sources]` файла `pyproject.toml`, затем `uv lock`:

```toml
pylibinfra = { git = "https://github.com/stit-core/pylibinfra.git", rev = "v1.0.0" }
```

## Лицензия и безопасность

Все шаблоны распространяются под лицензией Apache-2.0. Об уязвимостях пишите в Telegram
[@gommgo](https://t.me/gommgo), а не в публичные Issues.
