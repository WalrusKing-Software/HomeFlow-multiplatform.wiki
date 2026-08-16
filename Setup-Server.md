# Setup Server

This guide walks you through deploying the HomeFlow server on a Raspberry Pi (or any Docker-capable Linux host). The server stores your health data in an encrypted PostgreSQL database behind Keycloak authentication.

Estimated time: 30-60 minutes on a first deployment.

## Prerequisites

### Hardware
* **Raspberry Pi 5, 8 GB RAM** — Two JVMs run simultaneously (Keycloak and the Ktor server).
* **USB SSD or NVMe drive** — Do not run PostgreSQL on an SD card.
* **Official 27 W USB-C power supply**.

### Software
* **Raspberry Pi OS 64-bit** (Bookworm or newer).
* **Docker Engine**:
  ```bash
  curl -fsSL https://get.docker.com | sh
  sudo usermod -aG docker "$USER"
  # Log out and back in for the group change to take effect
  ```

### Remote Access
Choose one of the following access methods before starting:
* **Tailscale (Recommended)**: Install on the Pi and each client device. Provides a publicly-trusted TLS certificate and a stable hostname reachable from anywhere.
* **LAN-only**: A static DNS record on your router mapping `homeflow.lan` to the Pi's IP.

## Step 1 — Get the server files

Download `homeflow-server-X.Y.Z.zip` from the release page and unzip it on the Pi, or clone the repository to build from source.

```bash
unzip homeflow-server-X.Y.Z.zip -d homeflow-server
cd homeflow-server
```

## Step 2 — Create the environment file

Copy the example environment file and set strict permissions.

```bash
cp .env.example .env
chmod 600 .env
```

Edit `.env` and replace every `replace-with-*` placeholder:

| Variable | Value / Notes |
| :--- | :--- |
| `APP_HOSTNAME` | `homeflow.lan` (LAN) or `homeflow.<tailnet>.ts.net` (Tailscale) |
| `PUBLIC_KEYCLOAK_URL` | `https://<APP_HOSTNAME>` — **Must exactly match** `APP_HOSTNAME` or every JWT 401s on `iss` |
| `TZ` | Your timezone, e.g. `America/New_York` |
| `POSTGRES_PASSWORD` | `openssl rand -base64 24` |
| `POSTGRES_APP_PASSWORD` | A **different** password: `openssl rand -base64 24` |
| `KEYCLOAK_ADMIN_PASSWORD` | `openssl rand -base64 24` |
| `KEYCLOAK_CLIENT_SECRET` | Leave the placeholder for now — you will set it in Step 5 |
| `APP_ENCRYPTION_KEY` | **Set once, never change**: `openssl rand -base64 32`. Rotating this key makes all encrypted notes permanently unreadable. |

## Step 3 — Start the services

You can either pull a pre-built image (recommended) or build from source.

**Option A — Pull the pre-built image (Recommended)**
Edit `docker-compose.yml`: in the `backend` service, replace the `build:` block with:
```yaml
    image: ghcr.io/<owner>/homeflow-multiplatform-server:X.Y.Z
```
Then start the stack:
```bash
docker compose up -d
```

**Option B — Build on the Pi from source**
```bash
docker compose build   # Gradle runs inside the container; ~10 min on first run
docker compose up -d
```

Wait for Keycloak to start:
```bash
docker compose logs -f keycloak   # wait for "Listening on ...:8080"
```

## Step 4 — Run database migrations

The runtime image does not run migrations automatically. Run them once on first deploy, and again after any upgrade whose release notes mention schema changes.

```bash
# Build the migration runner (uses the build stage, which has Gradle + SQL)
docker build --target build -t homeflow-migrate -f server/Dockerfile .

# Find your project's network name
docker network ls --filter name=app-network

# Run the migration
source .env
docker run --rm --network <project>_app-network \
  -e DATABASE_URL="jdbc:postgresql://postgres:5432/${POSTGRES_DB}" \
  -e DATABASE_USER="${POSTGRES_USER}" \
  -e DATABASE_PASSWORD="${POSTGRES_PASSWORD}" \
  homeflow-migrate ./gradlew :server:flywayMigrate --no-daemon
```
*Replace `<project>_app-network` with your actual network name from the `docker network ls` output.*

## Step 5 — Keycloak post-import setup

The realm imports automatically on first Keycloak start, but three things must be configured manually. These commands run against the Keycloak container.

```bash
KC="docker compose exec -T keycloak /opt/keycloak/bin/kcadm.sh"
source .env
$KC config credentials \
  --server http://localhost:8080 \
  --realm master \
  --user "${KEYCLOAK_ADMIN_USER}" \
  --password "${KEYCLOAK_ADMIN_PASSWORD}"
```

**5a — Set the backend client secret**
```bash
BE_ID=$($KC get clients -r homeflow -q clientId=homeflow-backend --fields id --format csv --noquotes)
NEW_SECRET="$(openssl rand -base64 32)"
$KC update clients/$BE_ID -r homeflow -s secret="$NEW_SECRET"
echo "Copy this into KEYCLOAK_CLIENT_SECRET in .env: $NEW_SECRET"
```
Update `KEYCLOAK_CLIENT_SECRET` in `.env` to match, then restart the backend:
```bash
docker compose up -d backend
```

**5b — Assign the manage-users role (required for account deletion)**
```bash
$KC add-roles -r homeflow \
  --uusername service-account-homeflow-backend \
  --cclientid realm-management \
  --rolename manage-users
```

**5c — Create your user account**
```bash
$KC create users -r homeflow \
  -s username=<your-username> \
  -s email=<your@email.com> \
  -s emailVerified=true \
  -s enabled=true
$KC set-password -r homeflow --username <your-username> --new-password '<strong-password>'
```

**Note on Two-Factor Authentication**: The second factor is TOTP (a 6-digit authenticator-app code). Unlike a WebAuthn passkey, TOTP has no Relying Party ID and no hostname binding, so there is nothing to edit here for your `APP_HOSTNAME` — the same realm works whether you reach the server via `homeflow.lan` or a Tailscale hostname. You will enroll TOTP on first login — Keycloak shows a QR code you scan into Bitwarden or any authenticator app.

## Step 6 — TLS and hostname

Choose the deployment mode that matches your access plan.

### Option A: Tailscale (Recommended)
Tailscale provides a stable hostname reachable from anywhere and a publicly-trusted TLS certificate.

1. **Install Tailscale on the Pi**:
   ```bash
   curl -fsSL https://tailscale.com/install.sh | sh
   sudo tailscale up
   ```
2. **Configure Tailscale Admin Console**: Enable MagicDNS and HTTPS certificates. Note your hostname: `homeflow.<tailnet>.ts.net`.
3. **Get the TLS certificate**:
   ```bash
   sudo mkdir -p /opt/homeflow/tlscerts
   sudo tailscale cert homeflow.<tailnet>.ts.net
   sudo cp homeflow.<tailnet>.ts.net.crt homeflow.<tailnet>.ts.net.key /opt/homeflow/tlscerts/
   ```
4. **Update Caddyfile**: Edit `infra/caddy/Caddyfile` — replace `tls internal` with:
   ```
   tls /tlscerts/homeflow.<tailnet>.ts.net.crt /tlscerts/homeflow.<tailnet>.ts.net.key
   ```
5. **Update docker-compose.yml**: Add the volume mount to the `caddy` service:
   ```yaml
       volumes:
         - /opt/homeflow/tlscerts:/tlscerts:ro
         # ... existing volumes
   ```
6. **Update .env**: Set `APP_HOSTNAME` and `PUBLIC_KEYCLOAK_URL` to `https://homeflow.<tailnet>.ts.net`.
7. **Restart**:
   ```bash
   docker compose down
   docker compose up -d
   ```

**Certificate Renewal**: Tailscale certs are 90-day Let's Encrypt certificates. Caddy does not auto-renew certs it did not issue. Run `sudo tailscale cert homeflow.<tailnet>.ts.net` monthly and reload Caddy:
```bash
docker compose exec caddy caddy reload --config /etc/caddy/Caddyfile
```

### Option B: LAN-only
1. **DNS**: Add a static DNS record on your router: `homeflow.lan → <Pi IP>`. Add a DHCP reservation.
2. **Export Caddy's internal CA certificate**:
   ```bash
   docker compose cp caddy:/data/caddy/pki/authorities/local/root.crt ./caddy-root.crt
   ```
   You must trust this certificate on every device that runs the HomeFlow app.
   * **Desktop App**: In the "Connect to your server" screen, click "My server uses a private certificate…" and select `caddy-root.crt`.
   * **Android App**: Install via Settings → Security → Encryption & credentials → Install a certificate → CA certificate.
   * **Desktop OS / Login Browser**: Install `caddy-root.crt` as a trusted root CA in your operating system's certificate store.

## Step 7 — Verify

```bash
docker compose ps   # all services should show "Up"

# OIDC discovery — the issuer must match your APP_HOSTNAME
curl -sk "https://<APP_HOSTNAME>/realms/homeflow/.well-known/openid-configuration" \
  | python3 -c "import sys,json; print('iss:', json.load(sys.stdin)['issuer'])"
# Expected: https://<APP_HOSTNAME>/realms/homeflow

# Health check
curl -sk -o /dev/null -w '%{http_code}\n' "https://<APP_HOSTNAME>/health"
# Expected: 200
```

## Step 8 — Backups

Back up these items regularly and test a restore before you need it:
* `postgres_data` volume — your health database (`pg_dump | gpg`)
* `keycloak_data` volume — your realm and user accounts
* `caddy_data` volume — TLS certificates and private key

Enable Docker restart on boot:
```bash
sudo systemctl enable docker
```

## Upgrading

```bash
git pull   # or update the image tag in docker-compose.yml
# Check release notes — run migrations (Step 4) if schema changes are listed
docker compose build   # only if building from source
docker compose up -d
```
Volumes persist across `docker compose down` (without `-v`). Back up before upgrading.

## Troubleshooting

| Symptom | Likely Cause | Fix |
| :--- | :--- | :--- |
| Every API call returns 401 after login | `iss` mismatch — `PUBLIC_KEYCLOAK_URL` ≠ `APP_HOSTNAME` | Align them in `.env`; compare the live `iss` from Step 7 |
| TOTP code is rejected | Clock skew between server and device | Sync time (NTP) on the Pi and the phone/desktop; the realm allows ±30s |
| First login shows a passkey prompt | Keycloak running old passkey flow | Re-import the realm, or switch browser-flow binding to `browser-with-otp` |
| Lost the authenticator | TOTP secret lost | Keycloak Console → Users → Credentials → delete the OTP credential; it re-enrolls on next login |
| Migration fails | Ran inside the runtime image | Use the build-stage migration runner (Step 4) |
| Account deletion returns 403 | `manage-users` role missing | Re-assign the role (Step 5b) |
| Backend client auth fails | Secret in Keycloak ≠ `.env` | Re-run Step 5a |
| `*.ts.net` hostname won't resolve | MagicDNS off or device not enrolled | Enable MagicDNS; check Tailscale status on the device |
| Postgres/Keycloak port reachable | Dev overlay accidentally applied | Restart with `make prod` or plain `docker compose up -d` |
