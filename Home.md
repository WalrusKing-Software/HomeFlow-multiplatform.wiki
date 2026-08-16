# HomeFlow Multiplatform

HomeFlow is a secure, self-hosted period tracking application designed to help users monitor menstrual cycles, log symptoms, track pain, and record intimacy records. Originally built as a SvelteKit and Node web app, it has been rebuilt from the ground up as a Kotlin Multiplatform (KMP) project. It features native Desktop (Windows, macOS, Linux) and Android clients that communicate with a self-hosted Ktor backend.

Security and privacy are first-class concerns. Because health data is highly sensitive, HomeFlow is designed to be self-hosted on your own hardware (such as a Raspberry Pi or homelab server), ensuring you maintain complete ownership of your data.

## Core Features

HomeFlow allows users to log comprehensive daily data across the full menstrual cycle. The dashboard is fully customizable, allowing users to rearrange tracking categories to match their priorities.

* **Daily Health Tracking:** Log emotions, sleep quality, energy levels, digestion, skin conditions, and discharge.
* **Menstruation-Phase Tracking:** Track blood flow, collection methods, and cognitive states (mind) during active periods.
* **Detailed Pain Tracking:** Record pain with a 1-10 severity scale and precise anatomical locations using an interactive visual body diagram or organized dropdown menus.
* **Analytics & Predictions:** 
  * View predicted ovulation and period days on a calendar to identify fertile windows.
  * Track average cycle length, cycle variation over the past 6 months, and period length trends.
  * View historical sleep predictions based on logged sleep quality across different cycle phases.
* **Intimacy Records:** Track protection, drive levels, and other indicators securely.

## Deployment Modes

HomeFlow supports three distinct deployment modes to fit different privacy and connectivity needs:

1. **Local-Only (Mode A):** Run the desktop or Android app completely offline. All data is stored locally in an encrypted SQLCipher database. No server or Keycloak instance is required.
2. **Server-Connected (Mode B):** Stand up the self-hosted backend on your homelab. Clients connect over your local network (LAN) or Tailscale. Includes an "adopt a server" migration to securely lift existing local data to the server.
3. **Offline-Capable with Sync (Mode C):** Clients maintain a first-class local encrypted store and work fully offline. Changes automatically reconcile and sync with the server in the background whenever connectivity returns.

## Architecture & Tech Stack

The project utilizes a "Kotlin-everywhere" architecture, sharing the API contract and domain logic between the server and clients to prevent divergence.

* **Shared Core (`:core`):** Kotlin Multiplatform, `kotlinx.serialization`, and `kotlinx.datetime`. Contains API DTOs, cycle/analytics domain math, validation rules, and canonical error codes.
* **Server (`:server`):** Ktor (Netty engine), Exposed (DSL for type-safe SQL), HikariCP, and Flyway migrations over PostgreSQL 16.
* **Clients:** Compose Multiplatform with Material 3 (JVM for Desktop, Android).
* **Authentication:** Keycloak 26 utilizing OIDC Authorization Code flow with PKCE (S256) and TOTP 2FA.
* **Infrastructure:** Caddy 2 (Reverse Proxy with internal-CA TLS or Tailscale certs), Docker Compose.

## Security & Privacy Posture

* **Self-Hosted & Isolated:** A single server can serve multiple users (e.g., housemates) with strict row-level data scoping and database-enforced per-user isolation. Accounts are created by the server admin; self-registration is disabled.
* **Encryption at Rest:** The server utilizes application-layer AES-256-GCM encryption for sensitive database columns (such as daily notes and intimacy records). Local and offline modes utilize whole-database SQLCipher encryption, with the Data Encryption Key (DEK) stored exclusively in OS-level secure storage (Android Keystore / Desktop OS Keychain).
* **Secure Auth:** Access tokens are kept in memory only, while long-lived offline refresh tokens are stored in platform secure storage. App access is gated behind biometric prompts or passphrases.
* **Open Source:** Licensed under the GNU Affero General Public License v3.0 (AGPL-3.0).

## Navigating this Wiki

This Wiki serves as the central knowledge base for users, homelab admins, and developers. Use the Sidebar to navigate through:
* **Setup & Administration:** Guides for deploying the server stack and installing the clients.
* **Architecture:** Deep dives into the KMP boundaries, Ktor server layering, and Compose clients.
* **Security:** The threat model, encryption strategies, and authentication flows.
* **Development:** Branching strategies, testing layers, and the release pipeline.