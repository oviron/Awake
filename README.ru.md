<div align="center">

<img src="assets/icon-1024.png" alt="Awake" width="128" height="128">

# Awake

**Нативное приложение для строки меню macOS: не даёт маку засыпать, управляет закрытой крышкой, следит за перегревом, имеет CLI и хуки для ИИ-агентов.**

[English](README.md) · **Русский**

<p>
  <a href="https://github.com/oviron/Awake/releases/latest"><img src="https://img.shields.io/github/v/release/oviron/Awake?style=flat-square&color=3B5BDB&logo=github" alt="Последний релиз"></a>
  <a href="https://github.com/oviron/Awake/actions/workflows/check.yml"><img src="https://img.shields.io/github/actions/workflow/status/oviron/Awake/check.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=CI" alt="Статус CI"></a>
  <a href="https://github.com/oviron/Awake/releases/latest"><img src="https://img.shields.io/badge/macOS-14%2B%20·%20Intel%20%26%20Apple%20Silicon-162B3D?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+ Universal"></a>
  <a href="Package.swift"><img src="https://img.shields.io/badge/Swift-6.2%2B%20·%20Zero%20Deps-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift 6.2+ без зависимостей"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/oviron/Awake?style=flat-square&color=2B6CB0" alt="Лицензия MIT"></a>
</p>

<p>
  <a href="#возможности">Возможности</a> ·
  <a href="#скриншоты">Скриншоты</a> ·
  <a href="#установка">Установка</a> ·
  <a href="#cli-и-ии-агенты">CLI и ИИ</a> ·
  <a href="#архитектура-и-безопасность">Архитектура</a> ·
  <a href="#сборка-из-исходников">Сборка</a> ·
  <a href="#документация">Документация</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/menu-active-ru-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/menu-active-ru-light.png">
  <img src="docs/screenshots/menu-active-ru-dark.png" alt="Меню Awake в строке меню macOS" width="360">
</picture>

</div>

---

Awake — нативное приложение на SwiftUI и AppKit для macOS 14+ (Intel и Apple Silicon) **без единой внешней зависимости**. Оно предотвращает автоматический сон, при необходимости не даёт маку засыпать с закрытой крышкой через подписанный root-помощник, аварийно завершает все сеансы при перегреве и умеет автоматически держать мак бодрым во время работы терминальных команд и ИИ-агентов.

Основано на [Limitless](https://github.com/leboonducoin/Limitless) (`1728d8b`, MIT). Происхождение зафиксировано в [UPSTREAM.md](UPSTREAM.md).

## Возможности

- **Гибкие сеансы:** по таймеру, бессрочно, до выбранной даты/времени или пока работает процесс (`awake run` / `awake watch`).
- **Отдельное правило для закрытой крышки:** обычные сеансы предотвращают сон при простое через `caffeinate -i`; переключатель **Не засыпать с закрытой крышкой** (выключен по умолчанию) распространяет текущий активный сеанс на закрытие крышки через подписанный аутентифицированный root-помощник.
- **Защита от перегрева (fail-closed):** мгновенно завершает все сеансы при уровне тепловой нагрузки `serious` или `critical` (или при недоступности датчика), показывает уведомление и никогда не возобновляет сеанс автоматически после остывания.
- **Ограничения по питанию и заряду:** работа только от сети, только от аккумулятора или в обоих режимах, порог разряда (`0–80%`) и максимальная длительность сеанса.
- **Проверка реального состояния сна и журнал владения:** отслеживает фактическое состояние сна, выполняет ограниченное число попыток восстановления и ведёт защищённый журнал, чтобы восстанавливать только собственные блокировки.
- **CLI и хуки для ИИ-агентов:** `awake run`, `awake watch --pid`, `awake status --json` для скриптов, а также установка хуков и скилла одной командой для **Claude Code**, **Codex**, **Cursor** и **Gemini CLI** (мак не уснёт, пока агент думает или выполняет команды).
- **Touch ID для `sudo` (опционально):** отдельный изолированный компонент (`Awake Sudo.app`), который правит `sudo_local` и сохраняет вход по паролю как запасной вариант.
- **Автообновление с проверкой подписей и чистое удаление:** читает `release.json` (без лимитов GitHub API), проверяет SHA-256, ревизию исходников и подписи всех пяти исполняемых файлов; пункт **Удалить Awake** в контекстном меню удаляет приложение, помощник, симлинк CLI, автозапуск, настройки и хуки.
- **Русский и английский языки:** выбирается по порядку языков macOS (интерфейс, диалоги, уведомления, компонент Touch ID и CLI). Добавить новый язык можно папкой со strings-файлами ([Localization](Localization/README.md)).

## Скриншоты

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/menu-process-dark.png">
        <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/menu-process-light.png">
        <img src="docs/screenshots/menu-process-dark.png" alt="Слежение за процессами" width="320">
      </picture>
      <br><sub><b>Ожидание процессов</b> — не засыпать до завершения выбранных PID</sub>
    </td>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/menu-thermal-dark.png">
        <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/menu-thermal-light.png">
        <img src="docs/screenshots/menu-thermal-dark.png" alt="Защита от перегрева" width="320">
      </picture>
      <br><sub><b>Тепловая отсечка</b> — остановка сеанса при перегреве без автозапуска</sub>
    </td>
  </tr>
</table>
</div>

## Установка

> [!NOTE]
> **Сборки сообщества:** [релизы](https://github.com/oviron/Awake/releases) начиная с `0.3.0` подписаны собственным сертификатом автора и **не нотаризованы Apple**. При первом запуске macOS заблокирует приложение — разрешите запуск через **Системные настройки → Конфиденциальность и безопасность → Открыть в любом случае** ([инструкция Apple](https://support.apple.com/ru-ru/102445)). Автообновление принимает только сборки с той же подписью. Физическая приёмка по матрице ещё не завершена ([docs/testing.md](docs/testing.md)).

1. Скачайте `Awake-<version>-universal.zip` (и при желании сверьте контрольную сумму с `SHA256SUMS`) из [последнего релиза](https://github.com/oviron/Awake/releases/latest).
2. Распакуйте архив, перетащите **Awake.app** в **Программы** (`/Applications`) и запустите.
3. Нажмите на иконку в строке меню → **Включить Awake** и подтвердите запрос администратора macOS для установки помощника.

Подробности по Touch ID для `sudo`, проверке обновлений и полному удалению — в [docs/distribution.md](docs/distribution.md).

## CLI и ИИ-агенты

Поместите Awake в **Программы** и включите **Разрешить CLI и ИИ-задачи** в меню (команда `awake` установится автоматически):

```sh
# Не засыпать, пока выполняется команда (вывод и код возврата сохраняются)
awake run -- swift test

# Не засыпать, пока жив процесс, с порогом заряда 20%
awake watch --pid 12345 --battery-floor 20

# Посмотреть активные сеансы и телеметрию
awake status --json
```

Установка хуков жизненного цикла и скилла `awake` для ИИ-агентов (сначала закройте агент):

```sh
awake setup claude   # Claude Code
awake setup codex    # OpenAI Codex
awake setup cursor   # Cursor
awake setup gemini   # Gemini CLI
```

Полный список флагов CLI, формат ручного JSON-протокола и гарантии отката: [docs/cli.md](docs/cli.md).

## Архитектура и безопасность

```mermaid
flowchart LR
    UI["Awake.app<br/>Меню macOS"] -->|"Подписанный XPC<br/>(сертификат + ID)"| Helper["AwakeHelper (root)<br/>Реестр сеансов · Watchdog"]
    CLI["awake CLI и<br/>хуки ИИ"] -->|"Подписанный XPC<br/>(сертификат + ID)"| Helper
    Helper -->|"Сон при простое"| Caff["caffeinate -i"]
    Helper -->|"Закрытая крышка"| Pmset["pmset disablesleep<br/>+ журнал владения"]
    Helper -->|"Телеметрия"| Therm["Тепловая отсечка<br/>и порог заряда"]
    UI -.->|"Опционально · Отдельный XPC"| Sudo["Awake Sudo.app<br/>sudo_local Touch ID"]
```

- **Ограничение теплового датчика:** тепловое давление macOS — это грубая системная оценка Apple, а не датчик температуры и не гарантия безопасной работы закрытого ноутбука в рюкзаке или без вентиляции.
- **Глобальный флаг `disablesleep`:** параметр `pmset disablesleep` в macOS один на всю систему. Журнал владения сохраняет блокировку, существовавшую до старта Awake, но не может отличить более позднюю запись того же значения другой root-программой. Используйте только один инструмент для управления закрытой крышкой.
- **Блокировка экрана:** остаётся под управлением macOS; Awake не эмулирует сочетания клавиш для блокировки.

Подробнее: [docs/architecture.md](docs/architecture.md).

## Сборка из исходников

Требуется **Swift 6.2+** и macOS SDK (Xcode или Apple Command Line Tools). Внешние пакеты не скачиваются.

```sh
swift Tools/ProjectTool.swift check     # Сборка, тесты, swift-format, проверка локализаций
swift Tools/ProjectTool.swift strings   # Перегенерация английских строк из исходников
swift Tools/ProjectTool.swift asan      # Тесты с AddressSanitizer
swift Tools/ProjectTool.swift tsan      # Тесты с ThreadSanitizer
swift Tools/ProjectTool.swift bundle    # Ad-hoc .app для разработки (вне каталога git)
swift Tools/ProjectTool.swift preview   # Экспорт нативных PNG-превью для каждого языка
```

- Команды разработки не устанавливают системный помощник и не меняют настройки сна или `sudo`. Ad-hoc сборка отклоняет привилегированные операции.
- Переменная `AWAKE_OUTPUT_DIR` задаёт каталог вывода вне рабочего дерева git.
- Релизная сборка (`community-sign`, `community-package`) требует чистого дерева с коммитом, сертификат подписи и `AWAKE_SIGNING_KEYCHAIN` с путём к файлу связки ключей.

## Документация

| Документ | Содержание |
| --- | --- |
| [docs/distribution.md](docs/distribution.md) | Установка, подписи сообщества, Touch ID для `sudo`, обновления, удаление |
| [docs/cli.md](docs/cli.md) | Команды и флаги `awake`, хуки ИИ-агентов и скилл |
| [docs/architecture.md](docs/architecture.md) | Модули, XPC-доверие, управление питанием, журнал владения, автообновление |
| [docs/design.md](docs/design.md) | Гайдлайны нативного UI, доступность, материалы macOS 14+ и Liquid Glass |
| [docs/requirements.md](docs/requirements.md) | Системные требования и границы проекта |
| [docs/testing.md](docs/testing.md) | Автоматические проверки и матрица физической приёмки |
| [Localization/README.md](Localization/README.md) | Добавление и обновление переводов |
| [CHANGELOG.md](CHANGELOG.md) | История релизов |
| [SECURITY.md](SECURITY.md) | Модель безопасности и публикация уязвимостей |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Правила разработки и оформления PR |

## Отличия от исходного проекта

- Изолированные идентификаторы `io.github.oviron.Awake` (приложение, помощник, sudo-компонент, CLI), настройки, журнал и лента обновлений `oviron/Awake`.
- Телеметрия теплового давления с постоянной отсечкой при перегреве и запретом новых сеансов до остывания.
- Защита при закрытой крышке вынесена в отдельное правило текущего сеанса (по умолчанию выключена).
- Локализация приложения, компонента Touch ID и CLI (`en`, `ru`) с автоматической сверкой строк из исходников.

## Лицензия

[MIT](LICENSE) — оригинальное авторское право © 2026 Arthur Barreau сохранено. См. [UPSTREAM.md](UPSTREAM.md) и [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
