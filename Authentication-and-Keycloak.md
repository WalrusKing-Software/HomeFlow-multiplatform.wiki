# Authentication & Keycloak

Keycloak handles all identity and authentication for HomeFlow. The Ktor backend never stores passwords or manages sessions directly — it validates RS256 JWTs issued by Keycloak on every request. The desktop and Android clients obtain tokens via OIDC Authorization Code + PKCE (S256) against Keycloak directly.

## Clients and Their Purposes

The realm defines three separate clients. Do not consolidate them into one.

| Client ID | Type | Used by | Purpose |
| :--- | :--- | :--- | :--- |
| `homeflow-backend` | Confidential (has secret) | Ktor backend | JWT audience validation + Keycloak Admin API calls (account deletion) |
| `homeflow-android` | Public (no secret) | Android app | OIDC Auth Code + PKCE in Chrome Custom Tab; `offline_access` for long-lived sessions |
| `homeflow-desktop` | Public (no secret) | Desktop app | OIDC Auth Code + PKCE via system browser + loopback redirect; `offline_access` |

The two public clients are kept separate so each can use its own redirect URI scheme and session policy. The backend client is confidential because it runs server-side and needs to call the Keycloak Admin API to delete user accounts.

## Realm Settings

| Setting | Value | Reason |
| :--- | :--- | :--- |
| User registration | Disabled | Accounts are admin-provisioned; no self-signup |
| Forgot password | Disabled | Admin manages account recovery |
| Login with email | Enabled | Convenience |
| Duplicate emails | Not allowed | Avoids ambiguous login |

### Session & Token Lifetimes

| Setting | Value | Reason |
| :--- | :--- | :--- |
| Access token lifespan | 15 minutes | Short-lived tokens limit exposure window |
| SSO session idle / max | 8 hours | Workday session cap |
| Offline session idle | 30 days | App stays logged in across days behind the biometric gate |
| Offline session max | 90 days | Absolute ceiling on a stolen offline refresh token |

The 15-minute access token TTL applies to all platforms. The device never holds a long-lived access token — only the offline refresh token, which is gated behind a biometric/passphrase unlock on each app open.

### Brute Force Protection

| Setting | Value |
| :--- | :--- |
| Enabled | Yes |
| Max login failures | 5 |
| Wait increment | 30 seconds |
| Max wait | 15 minutes |
| Failure reset time | 12 hours |

## TOTP 2FA (Second Factor)

The second factor is TOTP (a 6-digit authenticator-app code), not a WebAuthn passkey.

**Why TOTP replaced passkeys:** A passkey's Relying Party ID must be a real, public domain. Android's Credential Manager refuses to surface any passkey provider for a private LAN hostname like `homeflow.lan`, so passkeys could never complete on the phone. TOTP has no domain/RP-ID dependency and works identically on desktop and Android with no re-enrollment if the hostname changes.

**Trade-off:** TOTP is not phishing-resistant the way a passkey is. For this self-hosted, LAN/Tailscale deployment the operator controls the hostname and login is not exposed to the public web, so the phishing surface is minimal.

### OTP Policy

| Setting | Value |
| :--- | :--- |
| OTP Type | Time Based (TOTP) |
| Algorithm | SHA1 (widest authenticator compatibility) |
| Number of Digits | 6 |
| Token Period | 30 seconds |
| Look Ahead Window | 1 |

### Enrollment

The `CONFIGURE_TOTP` required action is set as the default for all new users. On first login:
1. User enters username + password.
2. Keycloak fires the `CONFIGURE_TOTP` required action and shows a QR code.
3. User scans the QR into any authenticator app (Bitwarden, Aegis, Google Authenticator, 1Password, etc.).
4. User enters the 6-digit code to confirm.

Every subsequent login requires both the password and the current TOTP code.

### Authentication Flow: `browser-with-otp`

The realm binds a custom `browser-with-otp` flow:

```text
browser-with-otp (bound as Browser Flow)
  +-- Cookie (Alternative)
  +-- Kerberos (Disabled)
  +-- Identity Provider Redirector (Alternative)
  +-- browser-with-otp forms (Alternative sub-flow)
       +-- Username Password Form (Required)
       +-- browser-with-otp Conditional OTP (Conditional sub-flow)
            +-- Condition - User Configured (Required)
            +-- OTP Form (Required)
```

The conditional sub-flow means: if the user has a TOTP credential configured, challenge them for it. If not (first login), skip it and let the `CONFIGURE_TOTP` required action fire.

## The Audience Mapper (Critical)

This is the most commonly misconfigured part of a Keycloak + custom backend setup. Without it, every JWT validation fails with a 401.

By default, Keycloak does not include the backend client ID in the JWT `aud` (audience) claim. The Ktor server validates the `aud` claim on every request. If `homeflow-backend` is not in the `aud` claim, validation fails.

**Configuration:** On each public client (`homeflow-android` and `homeflow-desktop`):
1. Go to Clients -> [client] -> Client Scopes -> [client]-dedicated
2. Add mapper -> By configuration -> Audience
3. Set:
   - Name: `backend-audience`
   - Included Client Audience: `homeflow-backend`
   - Add to ID token: Off
   - Add to access token: On

The audience mapper is per-client. Without its own mapper, every request from that client 401s.

**Verification:** Decode a token at jwt.io and confirm the `aud` field contains `homeflow-backend`:
```json
{
  "aud": ["homeflow-backend", "account"],
  "iss": "https://<APP_HOSTNAME>/realms/homeflow",
  "sub": "...",
  "exp": ...
}
```

## OIDC Flow Summary

### Desktop (system browser + loopback redirect)

1. App opens the system browser to Keycloak's authorization endpoint with `client_id=homeflow-desktop`, `redirect_uri=http://127.0.0.1:<ephemeral-port>/oauth2redirect`, `code_challenge_method=S256`, and `scope=openid offline_access`.
2. User enters username + password + TOTP code in the browser.
3. Keycloak redirects to the loopback listener with the authorization code.
4. App exchanges the code + PKCE verifier for tokens.
5. Offline refresh token is stored in OS keychain; access token stays in memory.

### Android (Chrome Custom Tab + custom scheme)

1. App launches a Chrome Custom Tab to Keycloak's authorization endpoint with `client_id=homeflow-android`, `redirect_uri=org.homeflow.mobile:/oauth2redirect`, `code_challenge_method=S256`, and `scope=openid offline_access`.
2. User enters username + password + TOTP code in the Custom Tab.
3. Keycloak redirects to `org.homeflow.mobile:/oauth2redirect?code=...` which Android routes back into the app.
4. AppAuth exchanges the code + PKCE verifier for tokens.
5. Offline refresh token is stored in Keystore-backed `EncryptedSharedPreferences`; access token stays in memory.

### Token Exchange & Backend Validation

The token exchange and all backend validation are identical regardless of which client initiated the flow. The backend cannot tell a desktop request from an Android request beyond the `azp`/client in the token.

## JWT Validation (What the Server Checks)

The Ktor `Authentication` plugin validates the following claims on every `/api/v1` request. All must pass or the request is rejected with `401 UNAUTHORIZED`.

| Claim | Expected Value | Source |
| :--- | :--- | :--- |
| `iss` (issuer) | `https://<APP_HOSTNAME>/realms/homeflow` | `PUBLIC_KEYCLOAK_URL` + realm name |
| `aud` (audience) | Must contain `homeflow-backend` | Audience mapper |
| `exp` (expiry) | Must not be expired (15 min TTL + 30s leeway) | Token lifetime setting |
| `alg` (algorithm) | Must be `RS256` | Pinned to prevent algorithm-confusion attacks |
| `sub` (subject) | Must be a valid Keycloak user UUID | Used to look up or upsert the `users` row |

JWKS is fetched from `KEYCLOAK_INTERNAL_URL` (the Docker-internal URL `http://keycloak:8080`), cached, and refreshed on key rotation.

## User Account Setup

The server supports one or more user accounts. Every account is created by the admin — self-registration is disabled. To serve multiple users (e.g., housemates), repeat the steps below once per person; each gets a distinct account with fully isolated data.

### Creating a User Account

```bash
KC="docker compose exec -T keycloak /opt/keycloak/bin/kcadm.sh"

$KC create users -r homeflow \
  -s username=<your-username> \
  -s email=<your@email.com> \
  -s emailVerified=true \
  -s enabled=true

$KC set-password -r homeflow --username <your-username> --new-password '<strong-password>'
```

The `CONFIGURE_TOTP` action fires automatically on first login. Adding another user later requires no server restart or config change.

## Realm Export and Import

The realm configuration is stored in `infra/keycloak/realm-export.json` and imported automatically on first container start via the `--import-realm` flag.

**What the export includes:** Realm settings, all three client definitions with scopes and mappers, the `browser-with-otp` authentication flow, OTP policy, and required actions.

**What the export does NOT include:** User accounts, client secrets (environment-specific), and TOTP credentials (per-user).

### After Importing to a New Environment

1. Regenerate the `homeflow-backend` client secret (the server refuses to start on the dev-only secret unless `ALLOW_DEV_SECRETS=true`).
2. Update `KEYCLOAK_CLIENT_SECRET` in `.env`.
3. Assign `manage-users` role to the backend service account (verify this survived the import).
4. Create user accounts.
5. Have each user enroll TOTP on first login.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| All requests return 401 after login succeeds | Audience mapper missing or misconfigured | Decode the token at jwt.io; check that `aud` contains `homeflow-backend` |
| TOTP prompt does not appear | `browser-with-otp` flow not bound, or user has no OTP credential | Verify Authentication -> Bindings; check Users -> Credentials |
| TOTP code is rejected | Clock skew between server and device | Sync NTP on both; the realm allows a 30-second window |
| JWT `iss` claim mismatch | `KC_HOSTNAME` does not match `PUBLIC_KEYCLOAK_URL` | Align them; the issuer in the token must match what the server expects |
| Service account missing `manage-users` after import | Role assignment does not always survive realm import | Re-assign via Clients -> `homeflow-backend` -> Service Account Roles |
| Android: login fails with "invalid redirect_uri" | Redirect URI mismatch | Must be exactly `org.homeflow.mobile:/oauth2redirect` (single slash) |
| Android: login succeeds but every API call 401s | Audience mapper missing on `homeflow-android` | Add the mapper to the Android client's dedicated scope |
| Android: re-login required every launch | `offline_access` scope not granted | Verify the scope is assigned to `homeflow-android` and realm offline sessions are enabled |
| First login shows a passkey prompt instead of a code field | Realm still running the old passkey flow | Re-import the realm, or bind `browser-with-otp` and set `CONFIGURE_TOTP` as default |