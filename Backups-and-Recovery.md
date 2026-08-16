# Backups & Recovery

This document describes how to create and restore encrypted backups of the HomeFlow PostgreSQL database. 

Because a database backup is exactly as sensitive as the live database, it is never written to disk in plaintext. The plaintext SQL dump is streamed directly into `gpg` and only the encrypted result is written to disk. Backups are encrypted to a GPG public key; the matching private key is the only thing that can restore them and must be stored separately from the backup media.

## One-Time Setup

You need a GPG key pair whose public half is in the keyring on the backup host.

1. **Generate a key pair** (if you do not already have one):
   ```bash
   gpg --quick-generate-key "homelab-backups@yourdomain" default default 0
   gpg --list-keys
   ```
2. **Back up the private key** somewhere safe and offline:
   ```bash
   gpg --export-secret-keys --armor homelab-backups@yourdomain > backup-private-key.asc
   ```
   Move this to offline storage (NOT next to the backups), then delete the local copy. If you lose the private key, existing backups are unrecoverable.

## Create a Backup

The stack must be running (`docker compose up -d`). The backup script reads the database name and superuser from your `.env` file.

```bash
GPG_RECIPIENT=homelab-backups@yourdomain ./scripts/backup.sh
```
This writes the encrypted backup to `./backups/period_tracker_YYYYMMDD_HHMMSS.sql.gpg`. You can also specify an output directory:
```bash
GPG_RECIPIENT=homelab-backups@yourdomain ./scripts/backup.sh /mnt/external/pt-backups
```

## Restore a Backup

The private key matching the backup's recipient must be in your keyring. 

**Warning:** Restoring over the live database is destructive. The dump drops and recreates objects.

```bash
# Restore over the live database
./scripts/restore.sh ./backups/period_tracker_20260612_232349.sql.gpg

# Restore into a scratch database to test without touching live data
./scripts/restore.sh ./backups/period_tracker_20260612_232349.sql.gpg period_tracker_restore_test
```
The restore script runs with `ON_ERROR_STOP=1`, so a corrupt or partial backup fails loudly rather than producing a half-restored database.

## Verifying a Backup

A backup you have never restored is not a backup. To verify a round trip without risking live data:

```bash
# 1. Create a scratch database
docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c "CREATE DATABASE period_tracker_restore_test;"

# 2. Restore the backup into the scratch database
./scripts/restore.sh ./backups/<file>.sql.gpg period_tracker_restore_test

# 3. Compare row counts against the live DB, then drop the scratch DB
docker compose exec -T postgres psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" \
  -c "DROP DATABASE period_tracker_restore_test;"
```

## Important Notes

* **Application-Layer Encryption:** Application-layer encryption is independent of backup encryption. Even an unencrypted dump would still have `daily_logs.notes` and `daily_log_sex.encrypted_payload` as ciphertext, because those columns are encrypted by the app before they ever reach PostgreSQL. The GPG layer protects the rest of the schema and makes the backup safe to store off-box.
* **Keycloak Database:** The Keycloak database (`keycloak`) does not hold health data. It holds realm and user configuration and can be re-imported from `infra/keycloak/realm-export.json` if needed.
* The `backups/` directory is git-ignored.