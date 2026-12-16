<p align="center"><img src="assets/nordekor-logo.png" width="88" alt="Nordcore"></p>

# Project Atlas

Карта проектов: что сделано, на каком стеке, что можно показать публично,
а что остаётся private/NDA. **Код закрытых проектов здесь не публикуется.**


## Для кого

- **CTO / техлид:** проверяемый агентный контур, tool loop, MCP, human-gate.
- **Промышленный заказчик:** кейсы, ограничения, отсутствие autopilot/OT-write.
- **HR:** 4 флагмана, стек и ссылки на живые кейсы.

## Публикационная матрица

| Проект | Public | Private demo | NDA |
|---|---|---|---|
| Grok → DeepSeek bridge | ✅ код + 9 тестов + v1.0.0 | — | — |
| Vibro diagnostics | ✅ sanitized case + PDF + demo | движок/код | данные клиентов |
| NORDCORE Agent | ✅ схема + capability map + case | UI/демо | код, клиенты, метрики |
| Language Lab | ✅ case + UI screenshots + PDF | демо/данные | код, веса, данные |
| Profile / site / Atlas | ✅ | — | — |
| Nordcore Mini App | ⚠️ публичный код + PII | — | — |
| Nordcore main / Object Scan / Remote Expert | ❌ | ✅/по запросу | ✅ |
| Мобильные приложения | ❌ | ✅ | ✅ |

## Метрики: что можно

- Bridge: **9 tests**, release **v1.0.0**.
- Language Lab: **504 SFT-строки**, **79 слов**, **34/34 архетипа**, triad Qwen2.5-3B, **~200 steps × 3**, eval **0.852** — только как внутренняя метрика.
- Vibro: **RMS 3.8 мм/с**, **ISO-зона C**, пик **118 Гц** — только synthetic demo.

**Нельзя:** ROI, экономия, uptime, число клиентов, имена клиентов, реальные данные, «древний канон» Коловрата, непроверенные проценты.

## Легенда

- **Public case** — публичный sanitized-кейс/репозиторий.
- **Private demo** — код/данные закрыты, демо и разбор по запросу.
- **NDA** — только общее описание, детали под NDA.
- **Folded** — вошло в другой проект, отдельно не показывается.
- **Fork/Archive** — не считается своим проектом.

## Флагманы

| Проект | Что это | Стек | Статус | Ссылка |
|---|---|---|---|---|
| **NORDCORE Agent** | industrial agent platform: тикеты, смены, job, human-gate, MCP, evidence | Python, FastAPI, React/TS, Node, PostgreSQL, Docker | NDA / private demo | [case](https://github.com/veless222/nordicore-agent-case) |
| **Vibro Diagnostics** | ISO 10816-3, детерминированные правила, evidence-first отчёты | Python, FastAPI, rules, RAG | **Public case / private code** | [case](https://github.com/veless222/vibro-diagnostics-case) |
| **Grok → DeepSeek** | issue → GitHub Actions → DeepSeek → тесты → PR | Python, GitHub Actions, DeepSeek | **Public code** | [repo](https://github.com/veless222/grok-deepseek-bridge) |
| **Language Lab** | обучение агента русскому языку: два truth-domain, SFT/LoRA, IAA, витрина /lab/ | Python, SFT, LoRA/Qwen2.5-3B, IAA, web | **Public case (sanitized)** / private | [case](https://github.com/veless222/language-lab-case) |



> **Vibro (16.12.2026):** phase4 (operator cockpit/review, P1) deployed on a private host; full source remains private. Public sanitized case: [vibro-diagnostics-case](https://github.com/veless222/vibro-diagnostics-case).

> **«Коловрат»** — не отдельный проект, а символ в spatial-symbol системе Language Lab со статусом `modern_myth`; подробнее — в [Language Lab case](https://github.com/veless222/language-lab-case/blob/main/docs/kolovrat.md).

## Продукты и лаборатории

| Проект | Что это | Стек / ключевое | Статус |
|---|---|---|---|
| **Object Scan Lab** | iPhone LiDAR/ARKit → LAN-сервер → 3D/NeRF, QC и human-gate | Python, FastAPI, ARKit, NeRF/3D | Private demo |
| **Diagnostic Gateway** | CAN/ELM/J2534 + OBD/UDS в одном шлюзе, HTTP/WebSocket | Python, FastAPI, WebSocket, SocketCAN | Private demo / open-source candidate |
| **Skyblades** | Roblox Place: серверный полёт, 10 перьев, XP, учебный удар | Luau, Rojo, Roblox | Private demo |
| **Povilitel II** | Android-игра об ИИ-грамотности: сюжет, миссии, арена, TTS, parental controls | Kotlin/Java, Android SDK | Private demo |
| **BirdWatch** | распределённые биоакустика + видео: BirdNET, GPU, Hikvision, sandbox learning | Python, BirdNET, OpenCV, GPU | Private demo |
| **EcoSystem / cam-vision** | RTSP → YOLO → события, Docker, Telegram, dashboard, метрики | Python, YOLO, Docker, Prometheus | Private demo |
| **Portal Vedy** | детский мультсериал: сценарий → картинка → голос → сборка, QC | Python, ComfyUI, TTS, orchestration | Private demo |
| **Opti-Repair** | industrial vision + equipment modules, canonical evidence, read-only bridge | Python, FastAPI, Node, MongoDB, ClickHouse | Private demo |
| **DeepSeek Agent Pro** | AI-агент: планирование, файлы, веб, MCP (Git/Playwright), сессии | Python, DeepSeek API, MCP | Private demo |
| **Video Pipeline** | сборка/выгрузка видео: YouTube/Rutube/VK, планировщик | Python, ffmpeg, API uploaders | Private demo / supporting |
| **Remote Expert** | AR-платформа цифровых обходов и удалённой экспертизы для промплощадок | WebRTC/LiveKit, Android AR, on-prem | **NDA** |

## Свернуто / не отдельные проекты

| Проект | Почему |
|---|---|
| Vibro Stack (v1–v4) | итерации вибродиагностики; вошли в **Vibro Diagnostics** |
| Nordcore worktrees | рабочие копии одного репозитория, не продукты |
| `fish-speech`, `predictive-maintenance-mcp` | upstream forks, не свои проекты |
| `portal-vedy` remote | требует починки remote; проект остаётся private demo |



## Мобильные приложения

| Приложение | Платформа | Что делает | Стек | Статус |
|---|---|---|---|---|
| **Nordcore Console Mobile** | iOS + Android | Capacitor-оболочка пульта: чат, завод, deep links (`com.nordicore.console`) | Capacitor, Swift, Kotlin, web `dist` | Private demo |
| **Object Scan Lab** | iOS | iPhone LiDAR/ARKit-съёмка предмета → LAN-сервер → 3D/NeRF | Swift, ARKit, LiDAR, FastAPI | Private demo |
| **Povilitel II** | Android | Обучающая игра об ИИ: сюжет, миссии, арена, TTS, parental controls | Kotlin/Java, Android SDK | Private demo |
| **Family Safety RU** | iOS + Android | Референс семейной безопасности: Child/Parent, геозоны, офлайн-очередь | Swift (CoreLocation), Kotlin, PostgreSQL/Redis | Reference / private |
| **Paint by Numbers** | Android | Картины по номерам на планшете: каталог из изображений, Compose UI | Kotlin, Jetpack Compose, Android | Private demo |
| **Local Notebook** | Android | Локальный блокнот (`ru.nordicore.notebook`) | Kotlin, Android SDK | Demo / private |
| **Local LLM Agent** | Android | Демо локального LLM-агента (`ru.nordicore.localagent`) | Kotlin, Android SDK, local LLM | Demo / private |
| **Remote Expert** | Android + AR | AR-обходы и удалённая экспертиза для промплощадок | Kotlin, WebRTC/LiveKit, on-prem | **NDA** |

### Мобильные фикстуры / не продукты

| Что | Почему |
|---|---|
| `fixtures/iksar_glasses_companion` | фикстура companion-приложения для очков, не отдельный продукт |
| `fixtures/android_dev/scaffold_template` | шаблон Android-контура |
| `sandbox/android/DemoShop` | sandbox-демо, не портфолио-продукт |

`Skyblades` — Roblox Place, играется с мобильных, но не нативное iOS/Android-приложение; поэтому в этой таблице не учитывается.

## Не включено (пока)

| Что | Почему |
|---|---|
| `agent-factory`, `openclaw`, `Чатбот`, `проекты ИИ` | нет README/однозначной идентификации проекта; не публикую как «свой» без подтверждения |
| `backups`, `copilot-worktrees`, `vibro-bundle`, worktrees Nordcore | рабочие копии/бэкапы, не отдельные проекты |
| `fish-speech`, `predictive-maintenance-mcp` | upstream forks, не свои проекты |

Если что-то из этого — отдельный продукт, добавлю после подтверждения названия/статуса/NDA.

## Как читать

- Публичные кейсы — [vibro-diagnostics-case](https://github.com/veless222/vibro-diagnostics-case), [nordicore-agent-case](https://github.com/veless222/nordicore-agent-case), [grok-deepseek-bridge](https://github.com/veless222/grok-deepseek-bridge).
- Сайт: [veless222.github.io](https://veless222.github.io/)
- Код закрытых проектов, клиентские данные и NDA-детали не публикуются.

## Лицензия

Текст: MIT. Названия/логотипы — правообладателям.
