# Threat Model

This document defines the threat model for HomeFlow. The application is designed to be self-hosted on a private homelab network (LAN or Tailscale), with potential future internet exposure. This threat model must be revisited any time the deployment model changes.

*Note: This threat model originated during the initial web-app phase and references web-specific vectors (like XSS). The mitigations have been adapted and carried over to the current Kotlin Multiplatform (Ktor + Compose) architecture.*

## Assets to Protect

| Asset | Sensitivity | Why It Matters |
| :--- | :--- | :--- |
| Cycle & period logs | Critical | Can reveal pregnancy status, fertility windows, or reproductive choices. |
| Symptom & pain logs | Critical | Detailed health data; could infer medical conditions. |
| Sex & intimacy logs | Critical | Highly personal; reputational and legal risk if exposed. |
| Mood & mental health logs | High | Can reveal mental health conditions or emotional patterns. |
| User identity | High | Links all health data to a real person. |
| Database backups | Critical | Same sensitivity as live data; often overlooked. |
| Keycloak configuration | High | Misconfiguration breaks all auth guarantees. |

## Threat Actors

* **TA-1 (Legal / Government Authority):** High capability. Can compel disclosure from hosting providers. Cannot easily compel disclosure of data that is cryptographically unreadable. Primary adversary regarding reproductive health data.
* **TA-2 (Opportunistic External Attacker):** Medium capability. Automated scanning, credential stuffing. Low relevance while LAN-only; high if exposed to the internet.
* **TA-3 (Targeted External Attacker):** Low/Medium capability. Stalker, abusive partner, or private investigator targeting a specific user's data.
* **TA-4 (Compromised Dependency):** High capability if successful. Supply chain attack via a compromised Docker base image, Gradle dependency, or Keycloak plugin.
* **TA-5 (Physical Access):** High capability. Theft or physical access to the homelab hardware or the user's mobile device.
* **TA-6 (Accidental Operator Exposure):** Not malicious. Misconfiguration, committing secrets to git, or exposing a port unintentionally. Statistically the most likely cause of a real data exposure.

## Threat Scenarios & Mitigations

### TS-1: Legal Subpoena of Health Data
* **Actor:** TA-1
* **Attack Path:** Authority compels operator to provide database contents or backups.
* **Mitigations:** Application-layer encryption (operator cannot hand over readable data they cannot decrypt). Full account deletion permanently removes records. Minimize data collection.

### TS-2: Unauthenticated Access to API
* **Actor:** TA-2, TA-3
* **Attack Path:** Attacker accesses API endpoints without a valid session token.
* **Mitigations:** All routes require a validated JWT. Strict rate limiting on all endpoints. 

### TS-3: Horizontal Privilege Escalation (User A Reads User B's Data)
* **Actor:** TA-2, TA-3
* **Attack Path:** Authenticated user manipulates a resource ID to access another user's records.
* **Mitigations:** App-layer scoping (`WHERE user_id = <jwt_sub>`) is the primary control. Cross-user access returns `404`, never `403`. PostgreSQL Row Level Security (RLS) acts as a defense-in-depth backstop. Automated integration tests assert cross-user rejection.

### TS-4: Token Theft
* **Actor:** TA-2, TA-3
* **Attack Path:** Attacker steals auth tokens from the client device.
* **Mitigations:** Refresh tokens are stored in hardware-backed/OS secure storage. Access tokens are memory-only. App-open gate (Biometrics/Passphrase) is required before tokens are loaded. `FLAG_SECURE` prevents screen capture on Android.

### TS-5: Database Credential Compromise
* **Actor:** TA-2, TA-4
* **Attack Path:** Attacker obtains PostgreSQL credentials via a leaked `.env` file or misconfigured Docker port.
* **Mitigations:** Postgres has no published ports. The runtime app role has minimum necessary permissions (no DDL). Sensitive columns are application-layer encrypted.

### TS-6: Compromised Backup Media
* **Actor:** TA-1, TA-5
* **Attack Path:** Plaintext database backup on disk is accessed by an adversary.
* **Mitigations:** Backups are encrypted via GPG before writing to disk (`pg_dump | gpg`). Decryption keys are stored separately from backup media.

### TS-7: Keycloak Misconfiguration
* **Actor:** TA-6, TA-2
* **Attack Path:** Admin console exposed publicly, or overly permissive client configuration.
* **Mitigations:** Admin console is bound to `127.0.0.1` inside the Docker network and not routed by Caddy. MFA (TOTP) is enforced. Brute-force protection is enabled.

### TS-8: Supply Chain Attack via Dependency
* **Actor:** TA-4
* **Attack Path:** Malicious Docker base image or Gradle package executes arbitrary code.
* **Mitigations:** All Docker images are pinned by SHA256 digest. Gradle wrapper checksum is validated. Containers run as non-root users with `no-new-privileges`.

### TS-9: Accidental Secret Exposure
* **Actor:** TA-6
* **Attack Path:** Database password or Keycloak secret committed to git.
* **Mitigations:** `.gitignore` excludes `.env`. Pre-commit hooks scan for secrets. Server refuses to start if default dev secrets are detected in production.

### TS-10: Local-Only At-Rest Data Breach (Mode A)
* **Actor:** TA-5 (Physical access to client device)
* **Attack Path:** Attacker reads the local SQLDelight database file from the desktop or Android device.
* **Mitigations:** Whole-database SQLCipher encryption (AES-256). The DEK is stored exclusively in OS-level secure storage. App-lock gate required to load the DEK. DEK is wiped from secure storage on account deletion.

## Out of Scope

The following threats are acknowledged but considered out of scope for the current version:
* **Compromise of the homelab host OS:** Assumed that the underlying machine is kept patched and SSH is secured.
* **Keycloak zero-day vulnerabilities:** Mitigated by keeping Keycloak updated; no additional app-layer controls are feasible.
* **User device compromise:** If the user's device is fully compromised (e.g., malware with root access), no server-side control prevents data exposure.
* **Malicious homelab administrator:** The operator who runs the server has full system access by definition. User-to-user isolation is modeled (TS-3), but a rogue administrator is out of scope.

## Assumptions

1. The homelab machine is physically secured.
2. The operator is the only person with SSH or direct host access.
3. No third-party cloud services store or process user data (no S3, no external analytics).
4. The user is aware of and accepts the inherent risks of self-hosting sensitive health data.