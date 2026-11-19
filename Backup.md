**English** · [Español](Backup-es)

# Backup

CyberSnap has two layers of protection: automatic backups of settings and achievements, and a manual settings export. Captures and recordings are **not** part of either one; back up the data folder if you want to keep the images themselves. Everything is configured in **Settings → Backup & Data**.

## Automatic backups

| Setting | Options / Default |
|---|---|
| **Enable automatic backups** | On by default |
| **Backup frequency** | On startup / **Daily** / Weekly / Monthly |
| **Backups to keep** | 1–50, **3** by default |
| **Backup folder** | `%APPDATA%\CyberSnap\backups` by default; choose a custom folder or restore the default |

- Backups run while CyberSnap is open. A missed interval produces one catch-up copy the next time the app opens.
- An unavailable custom destination reports an error instead of silently writing somewhere else.
- The card shows the last and next backup times and a **Back up now** action. **Available backups** lists each filename, date, size, and its **Restore** / **Delete** actions; **Refresh** reloads the folder.
- Files use local timestamps, for example `CyberSnap-backup-2026-10-20_07-39-11.json`. Copies created in the same second receive short suffixes such as `_2`, and older filenames remain supported.
- Backups are written atomically and checked for integrity before old verified copies are removed. Damaged copies remain visible for inspection and cannot be restored.
- Restoring first creates a verified `CyberSnap-recovery-...json` copy of the current settings and achievements. The newest recovery copy is kept separately from the normal retention limit, and restoration preserves current credentials and backup preferences.

Managed backups contain settings and achievements, exclude credentials, captures and recordings, and use a verified archive format restored with their **Restore** action.

## Manual backup

| Action | Behavior |
|---|---|
| **Export** | Saves settings and achievements as `CyberSnap-settings.json`, with API keys and passwords redacted |
| **Import** | Loads a previously exported JSON settings file, replaces settings, and rolls back on failure |

Use **Import** for manual exports only; managed automatic backups are restored with **Restore**.

## Backing up the whole data folder

Captures, recordings and the gallery live under `%APPDATA%\CyberSnap` (roaming) and are not included in the settings backups:

1. Close CyberSnap
2. Copy the whole `%APPDATA%\CyberSnap` folder
3. Store the copy in a safe location

To restore, close the app, replace the folder with your backup, and start CyberSnap again.

## Related

- [Configuration Files](Configuration-Files) — every file and folder CyberSnap uses
- [Settings](Settings) — the Backup & Data tab and the factory reset
- [Gallery](Gallery) — where captures are stored and managed
