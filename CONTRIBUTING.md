# Contributing to Awake

Contributions, bug reports, translations, and physical hardware test reports are welcome.

## Prerequisites

- **macOS 14+** (Intel or Apple Silicon)
- **Swift 6.2+** with a macOS SDK (Xcode or Apple Command Line Tools)
- No external Swift packages are required or downloaded.

## Development Commands

Run all checks from the repository root:

```sh
swift Tools/ProjectTool.swift check     # Build, unit/integration doubles, swift-format, localization
swift Tools/ProjectTool.swift strings   # Regenerate Localization/en.lproj after text changes
swift Tools/ProjectTool.swift asan      # AddressSanitizer suite
swift Tools/ProjectTool.swift tsan      # ThreadSanitizer suite
swift Tools/ProjectTool.swift bundle    # Ad-hoc .app bundle (written outside the checkout)
swift Tools/ProjectTool.swift preview   # Render inert native PNG previews per language
```

- **Never place `.app` bundles inside the repository checkout** — Launch Services registers every bundle it sees. `ProjectTool.swift` writes to a temporary directory by default; use `AWAKE_OUTPUT_DIR` only with a path outside the checkout.
- An ad-hoc development bundle rejects privileged helper and `sudo` operations by design.
- Keep code formatted according to `.swift-format` (enforced by `check`).

## Adding or Updating Translations

User-facing text for the app, Touch ID component, and CLI lives in `Localization/`.
If you change English source strings, run `swift Tools/ProjectTool.swift strings` first, then update each language folder. See [Localization/README.md](Localization/README.md) for the exact workflow.

## Physical Acceptance Testing

Changes touching `AwakeHelper`, `AwakeSystem`, power management, updates, or `AwakeSudoHelper` require verification against the manual matrix in [docs/testing.md](docs/testing.md). Please state in your PR which automated checks and manual matrix items you ran, along with your macOS version and hardware.

## Pull Requests

1. Keep changes focused and preserve existing attribution (`LICENSE`, `THIRD_PARTY_NOTICES.md`, `UPSTREAM.md`).
2. Ensure `swift Tools/ProjectTool.swift check` passes with zero warnings.
3. Update relevant documentation in `docs/` if behavior changes.
