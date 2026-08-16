# Setup Desktop

This guide covers installing the HomeFlow desktop app and connecting it to your self-hosted server. The app is available for Windows, macOS, and Linux.

The app supports two primary modes:
* **Local-only (Mode A):** Data is stored on this computer only in an encrypted local database. No server is required.
* **Server-connected (Mode B / C):** Data lives on your HomeFlow server and syncs across devices. You can start in Mode A and move to Mode B later; local data can be securely uploaded to the server when you connect.

## Installation

Download the installer for your operating system from the latest release.

### Windows (.msi)
Double-click the `.msi` file and follow the prompts.

**SmartScreen Warning:** The installer is currently unsigned. If Windows shows a "Windows protected your PC" dialog, click **More info** then **Run anyway**. 
To avoid the dialog entirely, remove the "downloaded from the internet" mark before running the installer: right-click the `.msi` -> **Properties** -> tick **Unblock** -> **OK**, or run this in PowerShell:
```powershell
Unblock-File .\HomeFlow-X.Y.Z.msi
```

### macOS (.dmg)
1. Open the `.dmg` file.
2. Drag HomeFlow into your Applications folder.
3. Launch it from Applications.

**Gatekeeper Warning:** The app is currently unsigned. On first launch, macOS may say "HomeFlow can't be opened because it is from an unidentified developer." To open it: right-click the app in Finder and choose **Open**, then confirm in the dialog. 
Alternatively, from the terminal:
```bash
xattr -d com.apple.quarantine /Applications/HomeFlow.app
```

### Linux (.deb)
Install via your distribution's package manager or software center:
```bash
sudo apt install ./homeflow_X.Y.Z_amd64.deb
```

## First Launch & Connecting to a Server

On first launch, you will be prompted to choose a mode. 
* Tap **Use locally** to start immediately in Local-only mode. 
* Tap **Connect to a server** to enter your server's hostname (e.g., `homeflow.<tailnet>.ts.net`).

If connecting to a server, the app checks the server version and opens your system browser for login:
1. Enter your username and password.
2. **First login only:** Keycloak shows a QR code to set up two-factor auth (TOTP). Scan it into Bitwarden or any authenticator app, then enter the 6-digit code to confirm.
3. After login, the browser closes and the app switches to server-connected mode.

## Server with a Private Certificate (LAN setups)

If your server uses a private certificate (e.g., a LAN `homeflow.lan` install behind Caddy's internal CA), the desktop app (which runs on the JVM) will not trust it by default because it does not use the operating system's trust store.

1. On the "Connect to your server" screen, click **"My server uses a private certificate..."**
2. Select your server's CA file (the `caddy-root.crt` exported during server setup).
3. The app validates it, remembers it, and retries the connection.

*Note:* The login step opens your system browser, which *does* use the OS trust store. You must also install `caddy-root.crt` as a trusted root certificate in your OS to prevent TLS warnings during the browser login flow.

## Uploading Local Data (Mode A to Mode B Migration)

If you have accumulated data in local-only mode and want to move it to your server:
1. Go to **Settings** -> **Server** -> **Connect to a server**.
2. Enter your server hostname and tap **Connect**.
3. Log in via the browser.
4. The app detects your local data and shows an **Upload** prompt. Tap **Upload**.

The upload is idempotent: re-running it is safe. Data already on the server is preserved, and duplicate entries are skipped.

## Troubleshooting

| Symptom | Fix |
| :--- | :--- |
| Can't reach the server | Confirm the server is running (`docker compose ps` on the Pi). If using Tailscale, confirm both devices are enrolled and MagicDNS is enabled. |
| "Couldn't reach that server" / TLS error | For a private cert, use the "My server uses a private certificate..." option to select the CA. Otherwise, verify `APP_HOSTNAME` matches exactly. |
| Login opens browser but shows an error | Hostname mismatch between what you entered and the server's `APP_HOSTNAME`. Copy-paste the hostname. |
| "Invalid authenticator code" on 2FA step | Clock skew. Ensure your computer's time is accurate (TOTP is time-based). |
| macOS: app won't open at all | Run `xattr -d com.apple.quarantine /Applications/HomeFlow.app` in Terminal. |