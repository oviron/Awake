# Security Policy

## Supported Versions

| Version | Supported |
| --- | --- |
| 0.3.x | Yes |
| < 0.3.0 | No |

## Security Architecture

Awake runs a privileged root helper (`AwakeHelper`) and an optional Touch ID helper (`AwakeSudoHelper`). Both are designed around least privilege and fail-closed verification:

- **Reciprocal code-signature verification:** app, CLI, and helpers pin the exact executable identifier and leaf signing certificate on XPC connections.
- **No arbitrary execution:** helpers accept typed XPC operations only — no arbitrary shell commands or file paths.
- **Bounded XPC:** requests are bounded (`128 KiB` for the power helper, `1 KiB` for the sudo helper) with strict client and session limits.
- **Isolated `sudo` component:** `Awake Sudo.app` has its own bundle identity and administrator approval; it edits only `/etc/pam.d/sudo_local`, preserves password fallback, and rejects custom active rules.
- **Fail-closed ownership journal & thermal cutoff:** root-protected journal state restores only holds created by Awake; unsafe or unavailable thermal readings end sessions permanently.
- **Verified self-updates:** updates check `release.json` and verify archive size bounds, SHA-256 checksums, source revision metadata, and all five executable signatures before replacing the app.

## Community Signing Notice

Releases from `0.3.0` are community builds signed with the maintainer's own certificate and are **not notarized by Apple**. Installed copies only update to builds matching the same signing certificate.

## Reporting a Vulnerability

Please **do not** open a public GitHub issue for security vulnerabilities.

Report security issues privately via [GitHub Security Advisories](https://github.com/oviron/Awake/security/advisories/new). Include:

- Affected version and macOS version/architecture
- Steps to reproduce or proof of concept
- Impact assessment (e.g. XPC authorization, helper privilege boundary, update verification, CLI hook setup)
