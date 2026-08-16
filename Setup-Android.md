# Setup Android

This guide covers installing the HomeFlow Android app and connecting it to your self-hosted server.

**Requirements:**
* Android 8.0 (API 26) or newer.
* Chrome installed (used for the login browser flow).

## Installation

HomeFlow is distributed as a sideloaded APK and is not available on the Play Store.

### Step 1: Download the APK
Download `homeflow-android-X.Y.Z.apk` to your Android device via a browser, Tailscale file sharing, or a USB cable.

### Step 2: Allow installation from unknown sources
Android requires you to allow your file manager or browser to install apps from outside the Play Store.
1. Tap the downloaded `.apk` file.
2. If Android shows a security warning, tap **Settings** and toggle **Allow from this source** on.
3. Tap back, then **Install**.

### Step 3: Launch
Tap **Open** or find HomeFlow in your app drawer.

## Connecting to a Server

On first launch, choose **Connect to a server** and enter your server hostname (the `APP_HOSTNAME` value from your server's `.env` file). 

1. Tap **Connect**. A Chrome Custom Tab opens showing the Keycloak login page.
2. Enter your username and password.
3. **First login only:** Keycloak shows a QR code for TOTP 2FA. Open your authenticator app, scan the QR (or copy the setup key), and enter the 6-digit code.
4. The Custom Tab closes and the app switches to server-connected mode.

*Note on Passkeys:* Passkeys cannot be used with a private LAN hostname on Android. The phone's Credential Manager will not offer any passkey provider for a non-public domain like `homeflow.lan`. TOTP codes work everywhere.

## Server with a Private Certificate (LAN setups)

If your server uses a private certificate (e.g., `homeflow.lan` behind Caddy's internal CA), you must install the server's CA certificate on the device so both the app and the login browser trust it.

1. Copy `caddy-root.crt` to the phone.
2. Go to **Settings** -> **Security** -> **Encryption & credentials** -> **Install a certificate** -> **CA certificate**.
3. Select `caddy-root.crt`. (Android will warn that a third party could monitor traffic; this is expected for a self-installed CA).
4. **Important DNS Note:** The phone must resolve `homeflow.lan` via your router. If you use Private DNS (Settings -> Network & internet -> Private DNS), set it to **Off** or **Automatic**, or the hostname will not resolve on the LAN.

## Uploading Local Data

If you have existing local data and want to move it to your server:
1. Go to **Settings** -> **Server** -> **Connect to a server**.
2. Enter your hostname, tap **Connect**, and log in.
3. The app will detect local data and prompt you to **Upload**. 

The upload is idempotent and safe to re-run.

## Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| "App not installed" during installation | Incomplete APK download or unknown-sources is not enabled for your file manager/browser. |
| Can't reach the server (LAN) | Install the server's CA (`caddy-root.crt`), ensure the hostname is exactly `homeflow.lan`, and turn off Private DNS. |
| Login Custom Tab shows "invalid redirect_uri" | The `homeflow-android` Keycloak client's redirect URI doesn't match. Verify the server was set up with the unmodified `realm-export.json`. |
| App requires re-login every launch | The `offline_access` scope isn't granted to `homeflow-android` in Keycloak. |
| 2FA screen shows "invalid authenticator code" | Clock skew. Ensure the phone's date/time is set to automatic/network time. |