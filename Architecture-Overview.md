# Architecture Overview

HomeFlow is built on a "Kotlin-everywhere" philosophy using Kotlin Multiplatform (KMP). This architecture ensures that the API contract, domain logic, and validation rules are written once and compiled into both the Ktor backend and the Compose Multiplatform clients (Desktop and Android). This prevents divergence between the server and clients and guarantees type safety across the entire stack.

## Module Layout

The project is organized into five Gradle modules within a single repository:

| Module | Path | Role |
| :--- | :--- | :--- |
| `:core` | `core/` | Shared KMP library containing API DTOs (`kotlinx.serialization`), cycle/analytics domain math, validation rules, and canonical error codes. |
| `:server` | `server/` | Ktor (JVM) backend handling authentication, persistence, and encryption. Depends on `:core`. |
| `:app:shared` | `app/shared/` | Shared Compose UI, repository pattern, and authentication logic. Contains platform-specific `androidMain` and `jvmMain` source sets. |
| `:app:androidApp` | `app/androidApp/` | Thin Android entry point and packaging. |
| `:app:desktopApp` | `app/desktopApp/` | Thin Desktop (JVM) entry point and packaging. |

The `:core` module is pure Kotlin and contains no server-only or platform-specific dependencies. The server depends only on `:core`, never on the client modules.

## Deployment Modes

The architecture supports three distinct deployment modes, managed via an `AppMode` state machine in the clients:

1. **Local-Only (Mode A):** The app runs entirely offline. Data is stored in an on-device SQLCipher-encrypted database. No server or Keycloak instance is required.
2. **Server-Connected (Mode B):** The client connects to the self-hosted Ktor server. The server is the source of truth. Includes an "adopt a server" migration to lift existing local data to the server.
3. **Offline-Capable + Sync (Mode C):** The client maintains a first-class local encrypted store. All reads and writes hit the local database instantly. A background `SyncEngine` pushes pending changes to the server and pulls updates using a Last-Write-Wins (LWW) merge strategy based on `updatedAt` timestamps.

## Server Architecture (`:server`)

The backend is a Kotlin/Ktor application running on the Netty engine. It strictly follows a layered architecture:

* **Routes:** Deserialize requests, validate inputs using shared `:core` rules, call services, and serialize responses. No business logic or SQL.
* **Services:** Contain all business logic, including cycle phase predictions and application-layer encryption/decryption.
* **Repositories:** Handle all database access via Exposed (JetBrains' type-safe SQL DSL). Every repository function strictly scopes queries to the authenticated user's ID derived from the JWT.

**Infrastructure & Security:**
* **Database:** PostgreSQL 16, accessed via HikariCP. Migrations are handled manually via Flyway.
* **Authentication:** Keycloak 26 acts as the Identity Provider. The server validates RS256 JWTs and enforces audience mapping.
* **Encryption:** Application-layer AES-256-GCM encryption is applied to sensitive columns (e.g., `daily_logs.notes`, `daily_log_sex.encrypted_payload`) within the service layer.
* **Reverse Proxy:** Caddy 2 serves as the TLS edge, routing traffic to the backend and Keycloak.

## Client Architecture (`:app`)

The clients are built with Compose Multiplatform and Material 3. They utilize a repository pattern backed by a `HomeFlowDataSource` interface.

* **Remote Data Source:** Uses the Ktor HTTP client to communicate with the server. Tokens are managed via an `AuthController` that handles OIDC Authorization Code flows with PKCE (S256).
* **Local Data Source:** Uses SQLDelight 2.0 with platform-specific drivers (Android `AndroidSqliteDriver`, Desktop `JdbcSqliteDriver`). The entire database is encrypted using SQLCipher, with the Data Encryption Key (DEK) stored in platform secure storage (Android Keystore / OS Keychain).

Platform-specific concerns (such as biometric prompts, secure storage, and OIDC redirect handling) are abstracted using Kotlin's `expect`/`actual` mechanism, keeping the shared UI and business logic completely platform-agnostic.

## Infrastructure

The self-hosted stack runs via Docker Compose on a private network. Only the Caddy reverse proxy exposes ports (80/443). Recommended deployment targets a Raspberry Pi 5 over a Tailscale network to provide stable, publicly-trusted TLS certificates without opening inbound firewall ports.