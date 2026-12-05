# Project Atlas

Карта проектов: что сделано, на каком стеке, что можно показать публично,
а что остаётся private/NDA. **Код закрытых проектов здесь не публикуется.**

## Легенда

- **Public case** — публичный sanitized-кейс/репозиторий.
- **Private demo** — код/данные закрыты, демо и разбор по запросу.
- **NDA** — только общее описание, детали под NDA.
- **Folded** — вошло в другой проект, отдельно не показывается.
- **Fork/Archive** — не считается своим проектом.

## Флагманы

| Проект | Что это | Стек | Статус | Ссылка |
|---|---|---|---|---|
| **Nordicore Agent** | industrial agent platform: тикеты, смены, job, human-gate, MCP, evidence | Python, FastAPI, React/TS, Node, PostgreSQL, Docker | NDA / private demo | [case](https://github.com/veless222/nordicore-agent-case) |
| **Vibro Diagnostics** | ISO 10816-3, детерминированные правила, evidence-first отчёты | Python, FastAPI, rules, RAG | **Public case** | [case](https://github.com/veless222/vibro-diagnostics-case) |
| **Grok → DeepSeek** | issue → GitHub Actions → DeepSeek → тесты → PR | Python, GitHub Actions, DeepSeek | **Public code** | [repo](https://github.com/veless222/grok-deepseek-bridge) |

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
| Nordicore worktrees | рабочие копии одного репозитория, не продукты |
| `fish-speech`, `predictive-maintenance-mcp` | upstream forks, не свои проекты |
| `portal-vedy` remote | требует починки remote; проект остаётся private demo |


## Не включено (пока)

| Что | Почему |
|---|---|
| `agent-factory`, `openclaw`, `Чатбот`, `проекты ИИ` | нет README/однозначной идентификации проекта; не публикую как «свой» без подтверждения |
| `backups`, `copilot-worktrees`, `vibro-bundle`, worktrees Nordicore | рабочие копии/бэкапы, не отдельные проекты |
| `fish-speech`, `predictive-maintenance-mcp` | upstream forks, не свои проекты |

Если что-то из этого — отдельный продукт, добавлю после подтверждения названия/статуса/NDA.

## Как читать

- Публичные кейсы — [vibro-diagnostics-case](https://github.com/veless222/vibro-diagnostics-case), [nordicore-agent-case](https://github.com/veless222/nordicore-agent-case), [grok-deepseek-bridge](https://github.com/veless222/grok-deepseek-bridge).
- Сайт: [veless222.github.io](https://veless222.github.io/)
- Код закрытых проектов, клиентские данные и NDA-детали не публикуются.

## Лицензия

Текст: MIT. Названия/логотипы — правообладателям.
