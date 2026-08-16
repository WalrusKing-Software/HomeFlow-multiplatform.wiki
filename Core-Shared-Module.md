# Core Shared Module

The `:core` module is the shared Kotlin Multiplatform library that defines the API contract, domain math, validation rules, and error codes used by both the Ktor server and the Compose Multiplatform clients. It is the entire justification for the Kotlin-everywhere architecture.

## Why a Shared Module Exists

In the original HomeFlow web app, two things were duplicated across the Node backend and the SvelteKit/Android clients, and drifted independently:

1. **The API contract.** The backend defined response shapes in TypeScript; the Android client regenerated Kotlin models from `openapi.yaml`; the web client redeclared them again. Three sources of one truth.
2. **Cycle-phase math.** The phase-prediction logic existed in both `frontend/src/lib/cycle.ts` and `backend/src/modules/analytics/analytics.service.ts` — with subtly different ovulation windows (`+/-1 day` in one, `[ovu-1, ovu]` in the other). That divergence was a bug waiting to surface.

A shared module collapses both: the DTOs and the domain math are written once in `commonMain`, compiled into the Ktor server and both Compose clients, so the contract is a compile-time guarantee and the math cannot diverge.

## Two Shared Tiers

The project has two shared modules with different responsibilities:

| Module | Role | Dependencies |
| :--- | :--- | :--- |
| `:core` | Pure contract + domain logic. No Compose, no OS APIs. | Kotlin, kotlinx.serialization, kotlinx.datetime |
| `:app:shared` | Compose-aware client-shared module (UI, repository, auth). | Compose Multiplatform, Ktor client, SQLDelight |

The server depends only on `:core`, never on `:app:shared`. The `:core` module must have zero server-only or Android-only dependencies. If something needs a JDBC driver, the Android Keystore, or a JVM crypto provider, it does not belong in `:core`.

## What Lives in `:core`

### 1. DTOs (`dto/`)

Every request and response body the API exchanges, as `@Serializable` data classes using `kotlinx.serialization`. These replace the OpenAPI-generated models entirely.

- One file per resource group, mirroring the API contract (cycles, daily-logs, pain, symptoms, analytics, preferences, users, ref-data, import/export).
- Dates stay as `String` (ISO-8601 `yyyy-MM-dd`) at the wire boundary — parse into `kotlinx.datetime.LocalDate` inside `domain/`, not at the DTO.
- The `daily_log_sex` payload is exchanged as a plaintext `List<String>` of option IDs in the DTO. The DTO never sees ciphertext — encryption is a server-only concern. The server encrypts after deserialization and decrypts before serialization.

### 2. Domain Math (`domain/`)

The cycle/analytics logic, ported once from the original web app and deduplicated. Pure functions over already-fetched data — no DB, no HTTP.

| Function | Purpose |
| :--- | :--- |
| `cycleDayNumber(start, on)` | 1-based day number; start date = day 1 |
| `cycleLength(cycle)` | Inclusive length; `null` for the open cycle |
| `predictPhase(cycleDay, avgCycle?, avgPeriod?)` | Assigns the current cycle phase |
| `cycleStats(closedCycles)` | Mean cycle length, 6-month population stddev, mean period length; `null` under 2 closed cycles |
| `ovulationPredictions(mostRecentStart, avgCycleLength)` | Next 3 cycles; ovulation = period start - 14 days |
| `bucketSleepByPhase(...)` | Phase bucketing + top-3 most-common, min sample size 5 |

Constants also live here: `DEFAULT_CYCLE_LENGTH = 28`, `DEFAULT_PERIOD_LENGTH = 5`, `PHASE_LABELS`, and the `CyclePhase` enum.

The server owns the queries that feed these functions (it reads the DB); the clients call the same functions over data fetched from the API. The math is shared; the data access is not.

### 3. Validation (`validation/`)

Input rules that both sides enforce:
- A cycle's `endDate` must not precede `startDate`
- Dates must not be in the future
- A daily-log date must fall within its cycle
- Pain severity is 1-10
- Dashboard category order must list every category exactly once

The client validates for fast UX feedback; the server re-validates as the security boundary (never trust the client). Same code, two call sites.

### 4. The Error Contract (`ApiError.kt`)

The canonical error shape and code enum:

```kotlin
@Serializable data class ApiError(val error: ErrorBody)
@Serializable data class ErrorBody(val code: ErrorCode, val message: String)

enum class ErrorCode {
    UNAUTHORIZED, FORBIDDEN, RESOURCE_NOT_FOUND,
    VALIDATION_ERROR, CONFLICT, INTERNAL_ERROR
}
```

The Ktor server serializes these; the client deserializes and pattern-matches on `code`. HTTP status mapping is a server concern, but the codes are shared.

## What Stays Server-Only (NOT in `:core`)

These touch secrets, the database, or the identity provider. They must never compile into a client binary.

| Concern | Reason |
| :--- | :--- |
| **Encryption** (AES-256-GCM of `daily_logs.notes` and `daily_log_sex.encrypted_payload`) | Uses `APP_ENCRYPTION_KEY`. Clients send/receive plaintext over TLS; they never hold the key, never see ciphertext. |
| **Database access** (Exposed, JDBC, Flyway, HikariCP, row scoping) | Row scoping is a server-side security invariant — clients cannot enforce it. |
| **Keycloak Admin API calls** and the confidential client secret | Secrets must never reach a client binary. |
| **JWT signature validation** | The server verifies; clients only carry tokens. |

## What Is Platform-Specific (in `:app:shared`, not `:core`)

Same interface in `commonMain`, different `actual` implementation per platform:

| Concern | Android (`androidMain`) | Desktop (`jvmMain`) |
| :--- | :--- | :--- |
| Token storage | Keystore-backed `EncryptedSharedPreferences` | OS keychain (DPAPI / secret-service / Keychain) |
| App-open gate | BiometricPrompt (strong, device-credential fallback) | OS credential prompt or app passphrase |
| Anti-screenshot | `FLAG_SECURE` on the window | Best-effort / N/A |
| OIDC redirect | `org.homeflow.mobile:/oauth2redirect` custom scheme | Loopback `http://127.0.0.1:<port>` redirect |

These are declared as `expect`/`actual` so `commonMain` repository code stays platform-agnostic.

## The One Rule

If a piece of code needs a secret, a database handle, or an OS API, it does not go in `:core`. Everything else that the server and a client would otherwise write twice — DTOs, cycle math, validation, error codes — does.