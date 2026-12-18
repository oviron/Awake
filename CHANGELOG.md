# Changelog

All notable changes to Awake are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [0.3.1] - 2026-12-12

### Fixed

- Menu-bar status item click now toggles the popover open and closed reliably.

## [0.3.0] - 2026-10-24

### Added

- Russian localization (`ru`) following the macOS language order across the menu, alerts, notifications, Touch ID for `sudo` component, and `awake` CLI.
- Compiler-extracted English base strings and localization validation in `swift Tools/ProjectTool.swift check`.
- Language-aware `preview` command to render native menu panels per localization.
- Named release keychain support (`AWAKE_SIGNING_KEYCHAIN`) so release signing leaves the user's keychain search list untouched.

### Fixed

- Explicit language selection when the `awake` CLI runs through its installed symlink.

## [0.1.0] - 2026-10-01

### Added

- Initial Awake release derived from [Limitless](https://github.com/leboonducoin/Limitless) (`1728d8b`, MIT).
- Isolated `io.github.oviron.Awake` bundle, helper, CLI, preferences, journal, and `oviron/Awake` release update identities.
- Thermal pressure telemetry with permanent fail-closed session cutoff and helper start rejection on unsafe readings.
- Separate **Keep awake with lid closed** session rule (off by default) with immediate toggle support.

[0.3.1]: https://github.com/oviron/Awake/releases/tag/v0.3.1
[0.3.0]: https://github.com/oviron/Awake/releases/tag/v0.3.0
[0.1.0]: https://github.com/oviron/Awake/commit/9604db4
