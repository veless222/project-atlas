# NORDCORE Project Atlas

![public](docs/assets/badge-1.png) ![портфолио](docs/assets/badge-2.png) ![MIT](docs/assets/badge-3.png)

![NORDCORE Project Atlas — Карта открытых проектов и инженерных кейсов](docs/assets/cover.png)

Как проверить вывод о вибрации, увидеть согласование отчёта или запустить тесты агента? Здесь собраны три публичных разбора и один проект с открытым кодом. Для каждого указано, что доступно читателю и где заканчивается пример.

[Сайт NORDCORE](https://nordicore.ru/) · [Портфолио](https://nordicore.ru/portfolio/) · [Мобильные приложения](#мобильные-приложения)

## Публикационная матрица

| Проект | Что можно проверить | Границы публикации |
|---|---|---|
| [NORDCORE Vibro](https://github.com/nordicore/vibro-diagnostics-case) | Как инженер получает зону C и какие данные нужны для уточнения причины | Скриншоты на синтетических данных. Движок и полевые измерения закрыты |
| [NORDCORE Agent](https://github.com/nordicore/nordicore-agent-case) | Как мастер смены проверяет основания и разрешает публикацию отчёта | Концепты интерфейса. Исходники платформы и доступ к оборудованию закрыты |
| [Language Lab](https://github.com/nordicore/language-lab-case) | Как интерфейс различает норму русского языка и авторское толкование | Демостенд. Корпус, код обучения и веса закрыты |
| [Grok → DeepSeek](https://github.com/nordicore/grok-deepseek-bridge) | Как GitHub Actions обрабатывает задачу и проверяет предложенный патч | Открыты код, тесты и [релиз v1.0.0](https://github.com/nordicore/grok-deepseek-bridge/releases/tag/v1.0.0). Для работы с моделью нужна отдельная настройка |

## Как устроена карта

```mermaid
flowchart TD
    A["Project Atlas"] --> B["Разобрать пример"]
    A --> C["Проверить код"]
    B --> V["Vibro · пороги и измерение"]
    B --> N["Agent · согласование и журнал"]
    B --> L["Language Lab · тип ответа и источник"]
    C --> G["Grok → DeepSeek · тесты и патчи"]
```

Схема показывает маршруты чтения. Проекты можно изучать независимо друг от друга.

1. **Диагносту** — в [PDF Vibro](https://raw.githubusercontent.com/nordicore/vibro-diagnostics-case/main/docs/case-study.pdf) сопоставьте таблицу на с. 5 с экраном на с. 7. В примере для жёсткой опоры группы G2 значение 3,80 мм/с лежит между 2,8 и 4,5 мм/с. Так получена зона C. Для проверки гармоник нужна частота вращения.
2. **Руководителю смены** — на с. 5–7 [PDF Agent](https://raw.githubusercontent.com/nordicore/nordicore-agent-case/main/docs/case-study.pdf) найдите запрос, решение мастера и запись в журнале. Проверьте, на каком этапе разрешена публикация.
3. **Редактору** — в [материалах Language Lab](https://github.com/nordicore/language-lab-case/blob/main/docs/screens/word.png) найдите метку `bukvitsa_interpretive`. В [карточке источника](https://github.com/nordicore/language-lab-case/blob/main/docs/kolovrat.md) сравните категорию `modern_myth` и статус проверки `draft`.
4. **Разработчику** — откройте [тесты моста](https://github.com/nordicore/grok-deepseek-bridge/blob/main/tests/test_grok_deepseek_agent.py). По ним можно изучить ограничения на изменение файлов до настройки рабочего процесса GitHub Actions.

## Быстрая проверка карты

В корне полной копии этого репозитория выполните команду. Достаточно Python 3.

```bash
python3 - <<'PY'
from pathlib import Path
text = Path("README.md").read_text(encoding="utf-8")
for project in ("nordicore-agent-case", "vibro-diagnostics-case", "language-lab-case", "grok-deepseek-bridge"):
    if f"https://github.com/nordicore/{project})" not in text:
        raise SystemExit(f"Нет ссылки на {project}")
print("Все четыре ссылки есть в README")
PY
```

Проверка ищет адреса в тексте. Для проверки доступности откройте выбранный проект в браузере без авторизации. У кейсов должны открыться PDF и иллюстрации, у моста — исходный код и каталог тестов.

## Другие проекты и прототипы

Здесь перечислены направления из портфолио. Для закрытых работ приведено только общее описание. Возможность показа материалов согласуется отдельно.

| Направление | Задачи и технологии |
|---|---|
| Object Scan Lab | Съёмка объекта с LiDAR и ARKit, построение 3D-модели и контроль качества |
| Diagnostic Gateway | Обмен диагностическими сообщениями CAN, OBD и UDS через общий интерфейс |
| BirdWatch и EcoSystem | Анализ звука и видео, распознавание событий в потоках с камер |
| Portal Vedy и Video Pipeline | Подготовка иллюстраций, озвучивание, сборка видео и контроль материалов |
| DeepSeek Agent Pro | Планирование задач и работа с файлами и инструментами MCP |
| Skyblades | Игровой прототип на Luau для Roblox |

## Мобильные приложения

- **iOS и Android** — мобильная консоль на Capacitor и прототип семейной безопасности с геозонами.
- **iOS** — съёмка объектов для Object Scan Lab.
- **Android** — учебная игра Povilitel II, раскраска по номерам, локальный блокнот и демонстрация языковой модели.

[Обзор мобильных проектов](https://nordicore.ru/portfolio/projects.html#mobile) · [Примеры экранов](https://nordicore.ru/portfolio/apps.html)

## Ограничения и лицензия

Варианты сборки, рабочие копии, шаблоны и сторонние форки отдельно в портфолио не учитываются. Исследовательские примеры и демонстрационные измерения не подтверждают результат на конкретном предприятии. В промышленных кейсах решение остаётся за человеком, команд оборудованию из этих материалов отправить нельзя.

У этого репозитория есть [лицензия MIT](LICENSE). Условия использования связанных материалов указаны в каждом проекте отдельно. По вопросам о карте — [профиль на GitHub](https://github.com/nordicore).
