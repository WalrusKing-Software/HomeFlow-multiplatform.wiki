# Security Overview

HomeFlow stores highly sensitive menstrual and sexual-health data. Because of the legal, reputational, and personal risks associated with this data, security is a first-class concern at every layer of the application, not an afterthought. 

This page outlines the core security invariants, the results of the full-stack security audit, and how to report vulnerabilities.

## Core Security Model

The architecture enforces several non-negotiable invariants:

* **Row-Level Scoping:** Every server read and write of health data is scoped to the `userId` extracted from the validated JWT. The `user_id` is never accepted from the request body. Cross-user access attempts return `404 RESOURCE_NOT_FOUND` (never `403 FORBIDDEN`) to prevent user enumeration.
* **Encryption at Rest (Server):** Highly sensitive columns (`daily_logs.notes` and `daily_log_sex.encrypted_payload`) are encrypted at the application layer using AES-256-GCM before being written to PostgreSQL. The database only ever stores ciphertext.
* **Encryption at Rest (Clients):** Local-only (Mode A) and offline-capable (Mode C) clients use whole-database SQLCipher encryption. The Data Encryption Key (DEK) is stored exclusively in OS-level secure storage (Android Keystore / Desktop OS Keychain).
* **Authentication:** Identity is managed by Keycloak using OIDC Authorization Code flow with PKCE (S256) and TOTP 2FA. The Ktor server strictly validates RS256 JWT signatures, `iss`, `aud`, and `exp`.
* **Zero PII Logging:** Request/response bodies, health data, tokens, and plaintext user IDs are never logged. Logback is configured to prevent accidental PII leakage.
* **No Secrets in Client Binaries:** The `:core` shared module contains no server-only dependencies. Encryption keys, database credentials, and Keycloak client secrets never compile into the desktop or Android apps.

## Audit Baseline (Verified Correct)

A full-codebase security audit was conducted on 2026-07-14. The following invariants were verified by direct code inspection and are considered the baseline. Any future changes must preserve these behaviors:

### Server (`:server`)
* **JWT Validation:** RS256-only via RSA JWKS (algorithm-confusion attempts fail). JWKS is cached and rate-limited.
* **Encryption:** AES-256-GCM implementation validates key length (exactly 32 bytes), uses a fresh 12-byte `SecureRandom` IV per call, and hard-throws on tamper or wrong key.
* **Error Handling:** Unhandled exceptions result in a generic 500 message. Stack traces and internal messages never leak to clients or logs.
* **Unauthenticated Surface:** Strictly limited to `/health` and `GET /api/v1/version`.
* **Database Roles:** Runtime uses a DML-only restricted app role. Migrations run separately as a superuser.

### Clients (`:app`)
* **Token Storage:** Refresh tokens are stored in Android `EncryptedSharedPreferences` or the desktop OS keychain. Access tokens live in memory only.
* **PKCE S256:** Enforced client-side and required on the Keycloak client.
* **App-Lock Gate:** Refresh token usage is gated behind a strong factor (BiometricPrompt on Android, passphrase/credential prompt on desktop).
* **Anti-Screenshot:** `FLAG_SECURE` is set on Android.

### Infrastructure & CI
* **Network Isolation:** Production Docker Compose publishes only Caddy ports (80/443). Postgres, Keycloak, and the backend are internal-only.
* **Realm Hardening:** Registration and password-reset are disabled. Brute-force protection is on. PKCE S256 is required. Implicit and direct-access grants are disabled.
* **CI/CD:** Third-party GitHub Actions are pinned by SHA. Gitleaks and Semgrep are required via branch rulesets. Pre-commit hooks block `.env` files and hardcoded credentials.

## Hardening Plan

Following the audit, a strict hardening plan (`SECURITY-HARDENING-PLAN.md`) was executed to address identified findings. Implemented hardening measures include:
* **Per-Client Rate Limiting:** API rate limits are now keyed per client IP (via `X-Forwarded-For` from Caddy) rather than a single global bucket.
* **Sync Pagination:** The sync pull endpoint is paginated (500 changes per page) to prevent memory exhaustion.
* **HSTS & Body Caps:** Caddy sends `Strict-Transport-Security` headers and caps request bodies at 26 MB.
* **Container Privileges:** Containers run with `no-new-privileges`. Caddy drops all capabilities except `NET_BIND_SERVICE`. The backend runs on a read-only root filesystem.
* **Image Pinning:** All Docker base images are pinned by SHA256 digest to prevent tag-mutation supply-chain attacks.
* **Session Ceilings:** Offline refresh tokens now have an absolute 90-day maximum lifespan.
* **Android Backups:** `allowBackup="false"` is set in the Android manifest to prevent health data from leaving the device via cloud/adb backups.
* **Dev-Secret Guard:** The server refuses to start in production if the default dev-only Keycloak client secret is detected.

## Reporting a Vulnerability

Please do not open public issues for security problems. Report privately through:
1. **GitHub Private Vulnerability Reporting** (Preferred): Go to the repository's Security tab and click "Report a vulnerability".
2. **Email:** `shaydrew3334@gmail.com` (as a fallback).

**Include:**
* A description of the issue and its impact.
* The affected component (`:server`, client, Keycloak/Caddy config, deployment).
* Steps to reproduce or a proof of concept.
* Suggested remediation.

### Scope
**In Scope:** The Ktor server (auth, scoping, encryption), Desktop/Android clients (token storage, at-rest encryption), the shared `:core` contract, and the reference Docker/Keycloak deployment.
**Out of Scope:** Vulnerabilities in third-party dependencies (report upstream), issues requiring an already-compromised host or physical device access, and denial of service against a server the reporter does not own.

## Supported Versions

This project is pre-1.0 and released per component (server / desktop / android). Only the latest released version of each component receives security fixes.