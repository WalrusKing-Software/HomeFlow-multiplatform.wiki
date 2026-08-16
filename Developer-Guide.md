# Developer Guide

This page is the orientation document for anyone working on the HomeFlow codebase. It covers the environment, the git hosting setup, the non-negotiable architecture and security decisions, and where every authoritative specification lives. Read this before starting any task.

## What This Project Is

A self-hosted, Kotlin-everywhere rebuild of HomeFlow: a period tracking application containing highly sensitive menstrual health data. The server is self-hosted on a Raspberry Pi (or any homelab box) and accessed from a desktop app and an Android app that share most of their code.

The whole stack is Kotlin:

* **Server:** Ktor (JVM), Exposed over PostgreSQL, Flyway migrations.
* **Clients:** Compose Multiplatform + Material 3 — one codebase for desktop (JVM) and Android.
* **Shared:** a `:core` KMP module of DTOs + domain math + validation, compiled into both server and clients.
* **Infra (language-agnostic):** PostgreSQL, Keycloak (OIDC + TOTP 2FA), and Caddy (TLS reverse proxy).

### Gradle Modules

| Module | Path | Role | Package root |
| :--- | :--- | :--- | :--- |
| `:core` | `core/` | Pure shared: DTOs, domain math, validation, `ApiError` (no Compose/OS/DB) | `org.homeflow.core` |
| `:server` | `server/` | Ktor backend; depends on `:core` | `org.homeflow` |
| `:app:shared` | `app/shared/` | Shared Compose UI + repo + auth; `androidMain` / `jvmMain` actuals | `org.homeflow.app.shared` |
| `:app:androidApp` | `app/androidApp/` | Android entry point | `org.homeflow` |
| `:app:desktopApp` | `app/desktopApp/` | Desktop entry + packaging | `org.homeflow` |

Desktop is the `jvm()` target (`jvmMain` source set). The server depends on `:core` only — never on `:app:shared` or Compose.

The server supports multiple users, each with fully isolated data. A common deployment is a single person, but one self-hosted server can serve several users (e.g. housemates): each authenticates as their own Keycloak identity and the server scopes every health-data read/write to the `userId` derived from the validated JWT — never the request body. Accounts are admin-provisioned in Keycloak (self-registration stays disabled).

This is a ground-up reimplementation of the original Node/SvelteKit HomeFlow. The original's spec docs (data model, API, Keycloak, threat model) are authoritative requirements and have been copied here verbatim; its implementation docs have been ported to the Kotlin stack. Nothing in this repo is web-specific anymore.

## Environment & Tooling Rules

OS: Windows. The Bash tool runs on a POSIX compatibility layer (Git Bash/MSYS2), not a real Unix filesystem.

* **Never** run `find /`, `find ~`, `grep -r /`, or any unbounded recursive search from a root-ish path. MSYS2's `find`/`grep` will walk the entire `C:` drive through the Windows filesystem shim, which is extremely slow and can hang the session for hours.
* **Scope every search** to the project directory (use the `Glob`/`Grep` tools, which are fast and sandboxed), or to a specific cache directory when hunting for a dependency jar, e.g. `find ~/.gradle/caches -type f -iname 'some-lib*.jar'`.
* If a broad filesystem search is genuinely required (e.g. "where on this machine is X installed"), use PowerShell with `Get-ChildItem -Recurse` scoped to a specific drive/folder — never an unscoped Bash `find`.

## Git Hosting & Workflow (Forgejo)

This repo is hosted on self-hosted Forgejo, not GitHub, as of Aug 2026. A filtered mirror pushes to GitHub for releases only.

### Remote Setup — Verify Before Any Git Operation

Correct remote: `ssh://forgejo-personal/WalrusKing-Software/HomeFlow-multiplatform.git` — via the `~/.ssh/config` host alias `forgejo-personal`, never the raw IP and never `forgejo.thortower.net` (that hostname resolves to the reverse proxy, which does not forward the git SSH port).

Run `git remote -v` at the start of any session and confirm it matches before pushing anything.

Two Forgejo accounts exist (`WalrusKingSoftware` personal, `tower-admin` admin). Day-to-day work uses the `forgejo-personal` SSH alias only. Never use `forgejo-admin`.

### `main` and `develop` Are Protected — PRs Only, No Direct Push

Direct `git push origin develop` or `origin main` will be rejected by a pre-receive hook. This is not a bug — always branch, push the branch, then open a PR:

```bash
git checkout -b <type>/<short-description>
git push --set-upstream origin <type>/<short-description>
```

When opening the PR in the Forgejo web UI, the "Create PR" link Forgejo prints after `git push` defaults its base to `main` — always explicitly set the base to `develop` (or the correct target) before submitting. This has caused real mistakes; do not trust the default link.

### Branch-Flow Rules — Enforced by CI, Not Just Convention

`validate-branch-flow` (`.forgejo/workflows/branch-rules.yml` and the GitHub-side `.github/workflows/branch-rules.yml`) rejects PRs whose source branch prefix does not match what the target branch allows:

| Target | Allowed source prefixes |
| :--- | :--- |
| `main` | `release/x.y.z` only (optional `v` prefix, optional pre-release suffix) |
| `release/*` | `develop-*`, `feature/*`, `bugfix/*` |
| `develop` / `develop-*` | `feature/*`, `bugfix/*`, `docs/*`, `chore/*` (+ `dependabot/*` on the GitHub-side file only — Dependabot is GitHub-native and does not run against Forgejo) |

These two files must be kept in sync manually — nothing automates it. If you add a new allowed prefix, update both `.forgejo/workflows/branch-rules.yml` and `.github/workflows/branch-rules.yml`, in separate commits/PRs if needed (Forgejo's `validate-branch-flow` cannot test whether the GitHub-side file's YAML/bash is valid — only GitHub can). As of Aug 2026 the two files have already drifted at least once; check both before assuming they match.

### The Filtered GitHub Mirror — `.runignore`

`.forgejo/workflows/mirror-to-github.yml` is a manual-only (`workflow_dispatch`), force-push mirror of the full repo to GitHub, filtered by `.runignore` (excludes `__docs/`, `CLAUDE.md`, `.runignore` itself).

Critical gotcha: the workflow always reads the exclusion list from `main`'s copy of `.runignore` (`git show refs/heads/main:.runignore`), regardless of which branch triggered the run. Editing `.runignore` on `develop` alone has zero effect on what gets filtered — any real change must land on `main`.

Also note: `main`'s copy of `mirror-to-github.yml` is currently missing a fix (routes `target_repo` through an `env:` var to avoid a shell-injection pattern) that only exists on `develop` as of Aug 2026 — pending the next real release to carry it forward, deliberately not force-pushed to `main` outside normal release flow.

Known open risk, not yet resolved: Dependabot (GitHub-native, configured in `.github/dependabot.yml`, targets GitHub's `develop`) and the mirror's `--prune --force` push can conflict — a Dependabot PR merged on GitHub between mirror runs would be silently discarded on the next mirror push, since Forgejo is the source of truth and the mirror always overwrites GitHub's history wholesale. No fix decided yet; be aware before triggering a manual mirror run if GitHub-side Dependabot PRs are pending.

### CI — `.forgejo/workflows/` and `.github/workflows/` Coexist Deliberately

This is not migration leftover cruft — do not consolidate or delete either directory. CI-gate checks (`validate-branch-flow`, `build-checks`, `gitleaks`, `semgrep`) run on Forgejo, which is the required-status-check authority. Release/build pipelines (`release-*.yml`, `build-android-apk.yml`) deliberately stay on GitHub only (Windows/macOS build infra gap, GitHub Releases already working) — see Branching & Releases in this wiki for full rationale.

## Documentation Index

Read the relevant document before starting any task in that domain. These are authoritative — do not invent behavior that contradicts them.

| Document | What it covers | Read before... |
| :--- | :--- | :--- |
| `__docs/SHARED-MODULE.md` | What lives in `:core` vs server-only vs platform-specific | Adding anything to the shared module |
| `__docs/ARCHITECTURE-server.md` | Ktor layering, Exposed, auth, encryption, error handling | Any server work |
| `__docs/ARCHITECTURE-client.md` | Compose Multiplatform structure, auth flow, token storage, per-platform `actual`s | Any client work |
| `_planning/data-model.md` | Every table, column, constraint, index, seed data | Any migration or repository work |
| `_planning/data-model-sex-encryption-addendum.md` | Supersedes the `daily_log_sex` section of `data-model.md` | Any work touching the sex tracking table |
| `__docs/API.md` | Every route: method, path, request/response shape, error codes | Any route handler or client API call |
| `__docs/KEYCLOAK.md` | Realm config, clients, audience mapper, TOTP 2FA flow, JWT validation, OIDC | Any auth work |
| `__docs/threat-model.md` | Threat actors, scenarios, mitigations | Any security-sensitive decision |
| `_planning/SECURITY-HARDENING-PLAN.md` | Security audit baseline + hardening tasks and their status | Any security-sensitive change |
| `__docs/TESTING.md` | Test layers (kotlin.test/JUnit5, Testcontainers, Compose UI) | Writing any test |
| `__docs/DOCKER.md` | Containers, Caddy config, env vars, startup order | Any infra work |
| `__docs/DEPLOYMENT.md` | Pi deployment runbook; Tailscale + canonical hostname | Deploying to the homelab |
| `__docs/HOMELAB-TESTING.md` | Proxmox end-to-end runbook: server stack + desktop install + Mode A to B transition | End-to-end testing on the homelab |
| `__docs/BACKUP.md` | Encrypted backup/restore (`pg_dump \| gpg`) | Any backup / disaster-recovery work |
| `__docs/BRANCHING.md` | Branching model, release trains, CI gates | Any work on branches, PRs, CI |
| `__docs/RELEASE-PIPELINE.md` | Release packaging & GitHub Actions pipeline | Any release, packaging, or CI artifact work |
| `__docs/SETUP-SERVER.md` | End-user server setup guide (Pi, Docker, Keycloak, Tailscale/LAN TLS) | Any change to server deployment or first-run experience |
| `__docs/SETUP-DESKTOP.md` | End-user desktop install and server-connection guide | Any change to the desktop install or onboarding flow |
| `__docs/SETUP-ANDROID.md` | End-user Android sideload and server-connection guide | Any change to the Android install or onboarding flow |
| `COMPATIBILITY.md` | Client-server version compatibility matrix; tag formats for per-component releases | Any release that changes the API contract or min client requirement |
| `_planning/project-planning/features.md` | Feature requirements and UX notes | Any client UI work |
| `_planning/project-planning/project-overview.md` | Product overview | Orienting on the product |
| `CHANGELOG.md` | User-/developer-visible changes by version | After any behavior change |

## Non-Negotiable Decisions

These are fixed. Do not deviate without explicit instruction from the user.

### Architecture

* **Shared-first.** DTOs, cycle/analytics math, validation, and error codes live in `:core` and are written once. Never duplicate a DTO or domain rule between server and client.
* **Server layering:** Route -> Service -> Repository -> Exposed (DB). Never skip a layer. No SQL in route handlers. No business logic in repositories.
* **DB query layer:** Exposed only — no raw JDBC string-building, no ORM-style lazy graphs. (SQLDelight was considered and rejected for the server.)
* **Migrations:** Flyway. Migration files live under `server/src/main/resources/db/migration/`. Migrations are manual, never automatic on startup.
* **Clients:** Compose Multiplatform + Material 3. Platform differences are `expect`/`actual` in `:app:shared` (`androidMain`/`jvmMain`), never `if (isAndroid)` branching in shared code.

### Security

* **Row scoping:** every repository function that reads or writes health data includes `userId` from the validated JWT principal — never from the request body. This is a server-side invariant; clients cannot enforce it.
* **Encryption:** AES-256-GCM at the application layer for `daily_logs.notes` and `daily_log_sex.encrypted_payload`. Encrypt/decrypt happens in server service functions only — never in repositories, route handlers, the `:core` module, or any client. Clients exchange plaintext over TLS and never hold the key.
* **`daily_log_sex` is structurally different** from other symptom tables: a single `encrypted_payload TEXT` column (encrypted JSON array of option IDs), not per-row FKs.
* **Client token storage:** refresh token only in platform secure storage (Android Keystore-backed encrypted prefs; desktop OS keychain). Access token in memory only. Never in plaintext files, logs, or shared prefs.
* **No plaintext health data at rest on clients.** In server-connected (remote-only) mode, reads/writes go to the server and clients hold in-memory caches only. In local-only and offline modes, health data is persisted on-device in a SQLDelight store with whole-DB SQLCipher encryption (key derived from the user's passphrase). Health data is never written to plaintext files, logs, or unencrypted prefs.
* **`FLAG_SECURE` on Android;** best-effort screenshot/recents protection on desktop.

### Auth

* **Keycloak stays.** Two public clients (`homeflow-android`, `homeflow-desktop`) and the confidential `homeflow-backend` for the Ktor server's JWT validation + Admin API.
* **PKCE (S256) is required** on the Authorization Code flow for both public clients.
* **JWT validation checks:** `iss`, `aud` (must contain `homeflow-backend`), `exp`, `alg` (RS256 only). All must pass or return `401`.
* **The audience mapper must be configured in Keycloak** before JWT validation works — the single most common setup mistake.
* **2FA is password + TOTP** (authenticator-app code), handled inside the OIDC browser/Custom Tab flow by Keycloak. Desktop uses a loopback redirect; Android a custom scheme. (WebAuthn passkeys were the original second factor but were dropped: a passkey's RP-ID must be a public domain, and Android's Credential Manager will not surface any passkey provider for a private LAN hostname like `homeflow.lan`. TOTP has no domain binding and works on every platform.)

### Testing

* `kotlin.test` / JUnit5 for unit tests; Compose UI tests for client screens (`commonTest`).
* Integration tests use a real PostgreSQL via Testcontainers — do not mock the DB layer.
* Cross-user access must return `RESOURCE_NOT_FOUND`, not `FORBIDDEN` — this is a security test (do not reveal that another user's resource exists).

### Error Response Shape

All API errors use this exact shape. The Ktor status-pages/error handler enforces it — handlers throw typed errors, they do not format responses manually. The shape and codes are defined once in `:core` (`ApiError.kt`).

```json
{ "error": { "code": "RESOURCE_NOT_FOUND", "message": "Daily log not found for the given date." } }
```

| Code | HTTP Status |
| :--- | :--- |
| `UNAUTHORIZED` | 401 |
| `FORBIDDEN` | 403 |
| `RESOURCE_NOT_FOUND` | 404 |
| `VALIDATION_ERROR` | 400 |
| `CONFLICT` | 409 |
| `INTERNAL_ERROR` | 500 |

## What Never Gets Logged

These must never appear in any log output, on server or client:

* Request or response bodies
* Health data of any kind
* `user_id` values in plaintext in production
* Tokens, secrets, or credentials

Safe to log: HTTP method, route path, status code, response time, error codes.

The original Android client took care that the generated OkHttp client's BODY-level logging interceptor was not used. Preserve that posture: no body-level HTTP logging on any client, ever.

## Key Numbers and Values

| Thing | Value |
| :--- | :--- |
| Keycloak realm | `homeflow` |
| Backend Keycloak client | `homeflow-backend` (confidential) |
| Android Keycloak client | `homeflow-android` (public) |
| Desktop Keycloak client | `homeflow-desktop` (public) |
| App database name | `period_tracker` |
| Test database name | `period_tracker_test` |
| Keycloak database name | `keycloak` |
| Access token TTL | 15 minutes |
| Offline session idle / max | 30 days idle / 90 days max (`offline_access`) |
| Encryption algorithm | AES-256-GCM (server-side only) |
| JWT signing algorithm | RS256 (only — reject all others) |
| PKCE method | S256 |
| Android redirect URI | `org.homeflow.mobile:/oauth2redirect` |
| Desktop redirect URI | loopback `http://127.0.0.1:<port>/oauth2redirect` |

## Changelog Rule

After completing any task that adds or changes user-/developer-visible behavior, update `CHANGELOG.md` before considering the task done. An entry answers "what can I do now that I couldn't before?" — not "what files changed." Use the Keep-a-Changelog sections: Added / Changed / Fixed / Removed. Do not add entries for pure refactors, dependency bumps, or tooling changes with no behavior change.

## Common Gotchas

* **JWT validation 401s after a successful-looking login** -> the Keycloak audience mapper is missing/misconfigured; the `aud` claim must contain `homeflow-backend`.
* **`iss` claim mismatch** -> Keycloak's stamped issuer must match what the server expects; the canonical hostname (Tailscale `*.ts.net`) must line up across `APP_HOSTNAME` and `PUBLIC_KEYCLOAK_URL`.
* **TOTP code rejected** -> server/device clock skew (TOTP is time-based; check NTP), or the authenticator was enrolled against a since-recreated realm -> delete the stale OTP credential in Keycloak and re-enroll on next login.
* **Re-login required every launch** -> no `offline_access` granted, or offline session idle disabled in the realm.