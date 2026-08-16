# Changelog and Backlog

This page describes how the changelog is maintained and tracks planned work. The canonical `CHANGELOG.md` lives in the main repository and is the source of truth for all released changes; this wiki page explains the conventions and provides a summary view.

## Changelog Conventions

All notable changes are documented in `CHANGELOG.md` at the repository root. The format follows [Keep a Changelog](https://keepachangelog.com/).

**A changelog entry answers "what can I do now that I couldn't before?" — not "what files changed."** Implementation details (which files changed, which functions were refactored) belong in commit messages and pull request descriptions, not the changelog. Each entry should be a plain-language sentence describing user- or developer-visible behaviour that changed.

### Section Header Formats

The release pipeline uses these exact header formats to extract release notes:

| Release type | Header format |
| :--- | :--- |
| Combined release | `## [X.Y.Z] - YYYY-MM-DD` |
| Server only | `## [Server X.Y.Z] - YYYY-MM-DD` |
| Desktop only | `## [Desktop X.Y.Z] - YYYY-MM-DD` |
| Android only | `## [Android X.Y.Z] - YYYY-MM-DD` |
| Clients (both, no server) | `## [Clients X.Y.Z] - YYYY-MM-DD` |

### Keep-a-Changelog Sections

Each release section uses: **Added** / **Changed** / **Fixed** / **Removed**. Do not add entries for pure refactors, dependency bumps, or tooling changes with no behavior change.

## Release History Summary

### Version 0.1.0 - Alpha-1 (2026-07-04)

Initial Kotlin Multiplatform rebuild of HomeFlow (desktop + Android, self-hosted Ktor server). Highlights:

* Full local persistence engine (SQLDelight 2.0 + SQLCipher whole-DB encryption)
* Three deployment modes: Local-only (Mode A), Server-connected (Mode B), Offline-capable + sync (Mode C)
* Shared `:core` contract with deduplicated cycle/analytics domain math
* Ktor server with Keycloak OIDC + TOTP 2FA authentication
* AES-256-GCM application-layer encryption for notes and sex data
* Desktop installers (Windows MSI, macOS DMG, Linux DEB) and signed Android APK/AAB
* Release pipeline with per-component releases (server / desktop / android / clients)
* TOTP 2FA replaced WebAuthn passkeys (passkeys cannot work on Android with a private LAN hostname)
* AGPL-3.0 license

### Unreleased (next version)

Planned additions visible in the current unreleased changelog section:

* "Sync now" button (server-connected mode)
* Database-enforced per-user isolation (PostgreSQL row-level security as defense-in-depth)
* Export confirmation warning (plaintext JSON warning before export)
* Dev-only Keycloak client secret startup guard
* HSTS header and 26 MB request body cap on the reverse proxy
* `POSTGRES_SSLMODE` environment variable
* Clients-only release pipeline (`clients-vX.Y.Z` tags)
* Cancel button throughout server setup
* Dark mode with theme settings (System, Light, Dark, Classic Dark)

See the full `CHANGELOG.md` in the repository for complete details.

## Backlog

The backlog tracks planned features and improvements that have not yet been scheduled. The canonical backlog lives in `__docs/BACKLOG.md` in the repository.

*This section will be populated with the backlog contents. Please provide `BACKLOG.md` to complete this page.*

## Related Pages

* [Branching & Releases](Branching-and-Releases) — git model, release pipeline, compatibility matrix
* [Developer Guide](Developer-Guide) — changelog rule and documentation index