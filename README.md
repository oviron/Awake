<div align="center">

<img src="assets/icon-1024.png" alt="Awake" width="128" height="128">

# Awake

**Native macOS menu-bar keep-awake app with closed-lid control, thermal cutoff, CLI & AI agent hooks.**

**English** · [Русский](README.ru.md)

<p>
  <a href="https://github.com/oviron/Awake/releases/latest"><img src="https://img.shields.io/github/v/release/oviron/Awake?style=flat-square&color=3B5BDB&logo=github" alt="Latest Release"></a>
  <a href="https://github.com/oviron/Awake/actions/workflows/check.yml"><img src="https://img.shields.io/github/actions/workflow/status/oviron/Awake/check.yml?branch=main&style=flat-square&logo=githubactions&logoColor=white&label=CI" alt="CI Status"></a>
  <a href="https://github.com/oviron/Awake/releases/latest"><img src="https://img.shields.io/badge/macOS-14%2B%20·%20Intel%20%26%20Apple%20Silicon-162B3D?style=flat-square&logo=apple&logoColor=white" alt="macOS 14+ Universal"></a>
  <a href="Package.swift"><img src="https://img.shields.io/badge/Swift-6.2%2B%20·%20Zero%20Deps-F05138?style=flat-square&logo=swift&logoColor=white" alt="Swift 6.2+ Zero Dependencies"></a>
  <a href="LICENSE"><img src="https://img.shields.io/github/license/oviron/Awake?style=flat-square&color=2B6CB0" alt="MIT License"></a>
</p>

<p>
  <a href="#features">Features</a> ·
  <a href="#screenshots">Screenshots</a> ·
  <a href="#install">Install</a> ·
  <a href="#cli--ai-agents">CLI &amp; AI</a> ·
  <a href="#architecture--safety">Architecture</a> ·
  <a href="#building-from-source">Build</a> ·
  <a href="#documentation">Docs</a>
</p>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/menu-active-dark.png">
  <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/menu-active-light.png">
  <img src="docs/screenshots/menu-active-dark.png" alt="Awake menu-bar popover" width="360">
</picture>

</div>

---

Awake is a native SwiftUI/AppKit menu-bar utility for macOS 14+ (Intel and Apple Silicon) with **zero external package dependencies**. It prevents idle sleep, optionally keeps your Mac awake with the lid closed via an authenticated root helper, cuts off all holds under thermal pressure, and integrates with terminal commands and AI coding agents.

Based on [Limitless](https://github.com/leboonducoin/Limitless) (`1728d8b`, MIT). See [UPSTREAM.md](UPSTREAM.md) for provenance and [Changes from the imported source](#changes-from-the-imported-source).

## Features

- **Flexible keep-awake sessions:** timed presets, unlimited, until a specific date/time, or bound to a running process (`awake run` / `awake watch`).
- **Separate closed-lid rule:** ordinary sessions prevent automatic idle sleep via `caffeinate -i`; **Keep awake with lid closed** (off by default) optionally extends the same active session to lid closure through a signed, authenticated root helper.
- **Fail-closed thermal cutoff:** stops every hold immediately under `serious` or `critical` macOS thermal pressure (or an unavailable reading), shows feedback, and never auto-resumes an ended session after cooling.
- **Power-source & battery protection:** restrict sessions to AC power, battery, or both, with a configurable battery floor (`0–80%`) and optional maximum session cap.
- **Verified state & ownership journal:** observes real sleep-state transitions with bounded recovery and a root-protected ownership journal so Awake only restores holds it created.
- **CLI & AI agent hooks:** `awake run`, `awake watch --pid`, and `awake status --json` for scripts, plus one-command hook + skill setup for **Claude Code**, **Codex**, **Cursor**, and **Gemini CLI** (keeps your Mac awake while an agent is thinking or running tools, within your limits).
- **Optional Touch ID for `sudo`:** isolated helper component (`Awake Sudo.app`) that edits `sudo_local` while preserving password fallback.
- **Self-updating & clean removal:** checks `release.json` (no GitHub API rate limits), verifies SHA-256, source revision, and all five executable signatures; right-click **Uninstall Awake** removes the app, helper, CLI symlink, login item, preferences, and AI hooks.
- **English & Russian UI:** follows macOS language order across the menu, alerts, notifications, Touch ID helper, and CLI. Adding a language is a folder of strings files ([Localization](Localization/README.md)).

## Screenshots

<div align="center">
<table>
  <tr>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/menu-process-dark.png">
        <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/menu-process-light.png">
        <img src="docs/screenshots/menu-process-dark.png" alt="Process watch session" width="320">
      </picture>
      <br><sub><b>Process watch</b> — stay awake until selected processes exit</sub>
    </td>
    <td align="center" width="50%">
      <picture>
        <source media="(prefers-color-scheme: dark)" srcset="docs/screenshots/menu-thermal-dark.png">
        <source media="(prefers-color-scheme: light)" srcset="docs/screenshots/menu-thermal-light.png">
        <img src="docs/screenshots/menu-thermal-dark.png" alt="Thermal cutoff protection" width="320">
      </picture>
      <br><sub><b>Thermal cutoff</b> — stops holds permanently on serious/critical pressure</sub>
    </td>
  </tr>
</table>
</div>

## Install

> [!NOTE]
> **Community builds:** [Releases](https://github.com/oviron/Awake/releases) from `0.3.0` are signed with the maintainer's own certificate and are **not notarized by Apple**. macOS will block the first launch until you allow it under **System Settings → Privacy & Security → Open Anyway** ([Apple's instructions](https://support.apple.com/en-gb/102445)). Installed copies only auto-update to builds with the same signature. Physical acceptance checks remain pending ([docs/testing.md](docs/testing.md)).

1. Download `Awake-<version>-universal.zip` (and optionally verify against `SHA256SUMS`) from the [latest release](https://github.com/oviron/Awake/releases/latest).
2. Unzip, drag **Awake.app** into **Applications**, and open it.
3. Click the menu-bar icon → **Enable Awake**, then approve the macOS administrator prompt for the power helper.

See [docs/distribution.md](docs/distribution.md) for Touch ID for `sudo` setup, update verification, and full removal.

## CLI & AI Agents

Move Awake to **Applications** and enable **Allow CLI & AI tasks** in the menu (`awake` is linked automatically):

```sh
# Keep awake while a command runs (preserves stdout/stderr and exit code)
awake run -- swift test

# Keep awake while an existing PID is alive, with a 20% battery floor
awake watch --pid 12345 --battery-floor 20

# Inspect current sessions and telemetry
awake status --json
```

Install lifecycle hooks and the `awake` skill for your AI coding agent (close the agent first):

```sh
awake setup claude   # Claude Code
awake setup codex    # OpenAI Codex
awake setup cursor   # Cursor
awake setup gemini   # Gemini CLI
```

Full CLI flags, manual hook JSON protocol, and rollback guarantees: [docs/cli.md](docs/cli.md).

## Architecture & Safety

```mermaid
flowchart LR
    UI["Awake.app<br/>Menu Bar UI"] -->|"Signed XPC<br/>(exact cert + ID)"| Helper["AwakeHelper (root)<br/>Session Registry · Watchdog"]
    CLI["awake CLI &amp;<br/>AI Hooks"] -->|"Signed XPC<br/>(exact cert + ID)"| Helper
    Helper -->|"Idle sleep"| Caff["caffeinate -i"]
    Helper -->|"Optional lid rule"| Pmset["pmset disablesleep<br/>+ Ownership Journal"]
    Helper -->|"Telemetry"| Therm["Thermal &amp; Battery<br/>Fail-Closed Cutoff"]
    UI -.->|"Optional · Separate XPC"| Sudo["Awake Sudo.app<br/>sudo_local Touch ID"]
```

- **Thermal pressure caveat:** macOS thermal pressure is Apple's coarse system reading, not a physical temperature sensor and not a guarantee that a closed laptop can safely run in an enclosed bag or unventilated space.
- **Global `disablesleep` caveat:** the macOS `pmset disablesleep` flag is system-wide. Awake's ownership journal preserves a hold observed before Awake starts, but cannot attribute a later write of the same value by another privileged tool. Use one writer for closed-lid sleep.
- **Screen lock:** remains under macOS control; Awake never synthesizes layout-dependent lock-screen shortcuts.

Details: [docs/architecture.md](docs/architecture.md).

## Building from Source

Requires **Swift 6.2+** and a macOS SDK (Xcode or Apple Command Line Tools). No external packages are downloaded.

```sh
swift Tools/ProjectTool.swift check     # Build, unit/integration doubles, swift-format, localization
swift Tools/ProjectTool.swift strings   # Regenerate English base strings after text changes
swift Tools/ProjectTool.swift asan      # AddressSanitizer suite
swift Tools/ProjectTool.swift tsan      # ThreadSanitizer suite
swift Tools/ProjectTool.swift bundle    # Ad-hoc development .app (outside checkout)
swift Tools/ProjectTool.swift preview   # Render inert native PNG previews per language
```

- None of the development commands installs a helper or modifies system sleep or `sudo` settings. An ad-hoc development `.app` rejects privileged operations.
- Set `AWAKE_OUTPUT_DIR` to write build artifacts to a specific directory outside the repository checkout.
- Release builds (`community-sign`, `community-package`) require a clean committed tree, a signing certificate, and `AWAKE_SIGNING_KEYCHAIN` pointing to the keychain file.

## Documentation

| Document | Topic |
| --- | --- |
| [docs/distribution.md](docs/distribution.md) | Installation, community signing, Touch ID for `sudo`, updates, removal |
| [docs/cli.md](docs/cli.md) | `awake` CLI commands, options, AI agent hooks & skill |
| [docs/architecture.md](docs/architecture.md) | Modules, XPC trust model, power backend, ownership journal, updater |
| [docs/design.md](docs/design.md) | Native UI guidelines, accessibility, Liquid Glass / macOS 14+ materials |
| [docs/requirements.md](docs/requirements.md) | System requirements & scope |
| [docs/testing.md](docs/testing.md) | Automated checks & physical acceptance matrix |
| [Localization/README.md](Localization/README.md) | Adding or updating translations |
| [CHANGELOG.md](CHANGELOG.md) | Release history |
| [SECURITY.md](SECURITY.md) | Security model & vulnerability reporting |
| [CONTRIBUTING.md](CONTRIBUTING.md) | Development workflow & PR guidelines |

## Changes from the imported source

- Isolated `io.github.oviron.Awake` app/helper/sudo/CLI identities, preferences, journal, and `oviron/Awake` release update feed.
- Added thermal pressure telemetry with permanent fail-closed session cutoff and helper start rejection on unsafe readings.
- Made closed-lid protection a separate rule of the current session (off by default).
- Added localized UI, Touch ID component, and CLI (`en`, `ru`) with compiler-extracted string validation.

## Acceptance still required

A compiled development bundle does not prove closed-lid operation. Signed helper installation, physical lid transitions, AC/battery changes, system screen lock, helper/app crashes, reboot recovery, and removal must be verified on the target Mac; see [docs/testing.md](docs/testing.md).

## License

[MIT](LICENSE) — original copyright © 2026 Arthur Barreau preserved. See [UPSTREAM.md](UPSTREAM.md) and [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
