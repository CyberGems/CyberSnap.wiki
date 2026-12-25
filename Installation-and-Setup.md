**English** · [Español](Installation-and-Setup-es)

# Installation & Setup

This guide covers installing CyberSnap, first-run configuration, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **Operating system** | Windows 10 version 2004 (build 19041) or later |
| **Architecture** | x64 |
| **Processor** | Dual-core 2 GHz or equivalent |
| **Memory** | 4 GB |
| **Disk space** | ~500 MB plus space for captures |
| **Runtime** | .NET 10 Desktop Runtime included |
| **Privileges** | Standard user |

## Installation Methods

### Installer (Recommended)
1. Download `CyberSnap-Setup-{version}.exe` from [Releases](https://github.com/CyberGems/CyberSnap/releases/latest)
2. Run it as your normal Windows user (**no administrator rights or UAC elevation required**) and follow the wizard:
   - Choose the installation directory (`%LocalAppData%\Programs\CyberSnap` by default)
   - Optional tasks: **Run at startup** (unchecked by default), desktop shortcut, **CyberSnap Editor** desktop shortcut (`--editor`)
   - Start Menu entries (CyberSnap + CyberSnap Editor) are always created
3. Launch CyberSnap when complete

The setup wizard offers English, Spanish, German, French, Italian and Brazilian Portuguese, matching the interface languages.

Starting with version 1.20.1, installation is per user. **If you have an older all-users installation in Program Files, uninstall that copy before switching to this installer.** Removing the old machine-wide installation may require administrator approval; the new installer does not migrate it in place.

### WinGet (Windows Package Manager)

Install from the official Windows package source:

```powershell
winget install --id CyberGems.CyberSnap --exact --source winget
```

WinGet runs the same per-user Inno Setup installer, so no administrator rights are needed. Use `winget upgrade --id CyberGems.CyberSnap --exact` to update, `winget show --id CyberGems.CyberSnap --exact` to inspect the published version, and `winget uninstall --id CyberGems.CyberSnap --exact` to remove it. For unattended installs, add `--silent --accept-package-agreements --accept-source-agreements`.

Each version reaches WinGet only after moderator review. The published version can therefore lag behind [Releases](https://github.com/CyberGems/CyberSnap/releases/latest); install from the latest release when you need the newest build immediately.

### What the Installer Does
- Copies program files to the installation directory
- Registers the `.csnp` file association for the current user (`CyberSnap.Project` → `"<exe>" "%1"`, icon from the exe)
- Creates current-user Start Menu shortcuts (CyberSnap, CyberSnap Editor)
- Creates desktop shortcuts (only if tasked)
- Writes the same `HKCU\...\Run` startup value as the in-app toggle. The startup task is unchecked on fresh installs; selecting it turns startup on, and leaving it unchecked keeps startup off. Updates never remove or recreate the registration, so a change made later in Settings stays in effect.
- Registers one current-user Inno Setup uninstall entry. `CyberSnap.exe --uninstall` delegates to that uninstaller.

### Portable ZIP (No Installer)
Releases also ship a portable ZIP:
1. Download and extract it anywhere
2. Run `CyberSnap.exe` directly

> The ZIP is installation-free, but settings, gallery data, and logs still live in `%APPDATA%\CyberSnap`. Extracting it creates no installer-managed shortcuts or file associations. Startup is off by default for portable builds; the **Launch on startup** toggle in Settings is the only way to register it.

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberSnap installer; this is expected until Windows builds enough reputation for the file. The same can appear when launching the portable build.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

> SmartScreen is separate from UAC. The per-user installer does not request administrator elevation.

---

## First run

On the first launch, CyberSnap opens the three-step quick setup. You can reopen it anytime via **Settings → General → System → Quick setup** with **Show quick setup**:

1. **Welcome**: Language, theme, and accent tint
2. **Capture and saving**: Main shortcut, after-capture preset, and the save-to-file toggle
3. **Ready**: Quick tips and an option to open Settings

Use **Skip**, the close button, `Esc`, or `Alt+F4` to leave early. Every exit saves your choices and marks setup complete the first time. Detailed capture behavior, overlays, sound, the save folder, and other shortcuts stay in Settings.

Reopening the quick setup shows your current values and never wipes settings or data made outside of it.

---

## Updates

CyberSnap can check for new releases shortly after startup. The **Update notifications** switch is in Settings and is on by default.

The floating notice identifies CyberSnap and shows all release highlights in a panel with a vertical scrollbar. The action buttons stay visible below the notes, and the installed version appears alongside the available update.

1. Open **View on GitHub**, choose **Skip version** or **Later**, or start the download with **Update now**.
2. The notice shows download progress. Choose **Cancel download** or **Download in background**. The compact down-arrow button in the tray menu or widget reopens the notice.
3. In the installed edition, choose **Later** or **Restart to update**. In the portable edition, choose **Later** or **Open download folder** to find the ZIP and replace your portable copy manually.

### Manual Update
- Choose **Check Now** in About or use **Check for Updates...** in a Help submenu. About shows the result and opens the floating notice when a newer release is available.
- You can also download the installer or ZIP from the [latest release](https://github.com/CyberGems/CyberSnap/releases/latest). A per-user installer can update an existing per-user installation. When switching from an older Program Files installation, uninstall that machine-wide copy first.
- If you installed with WinGet, run `winget upgrade --id CyberGems.CyberSnap --exact`. WinGet only offers versions already published in the community source, so it may not offer the newest GitHub release yet.

---

## Auto-Start Configuration

### Enable/Disable
- **Settings → General → System → Launch on startup** (off by default on fresh profiles and in portable or development builds; the installer offers the initial opt-in for installed builds)
- Or: Windows Settings → Apps → Startup → Toggle CyberSnap

### How It Works
The in-app toggle writes and removes this value:
```
HKCU\Software\Microsoft\Windows\CurrentVersion\Run  →  "CyberSnap" = "<exe path>"
```
The installer writes and removes the same value, so there is no duplicate Startup-folder shortcut. Windows launches CyberSnap at sign-in without elevation. The registry value is the source of truth: on startup and when Settings opens, the app updates its saved preference to match what Windows has registered. Uninstalling removes the value even if startup was enabled later in the app.

---

## File Associations

The installer registers only **`.csnp`** (CyberSnap projects): double-click opens the file in the editor.

Image files get no shell integration. To edit an outside image:
- Drag and drop it onto the editor, or
- Run `CyberSnap.exe --editor "path\to\image.png"`, or
- Open the bare editor (`CyberSnap.exe --editor`) and use Open / Paste / New canvas

---

## Uninstallation

### Standard Uninstall
1. Windows Settings → Apps → Installed Apps
2. Find CyberSnap → **Uninstall**, or run `CyberSnap.exe --uninstall`. Both use the registered Inno Setup uninstaller for the current user.
3. If CyberSnap is still running, choose **Exit** from the tray icon menu, then click **Retry**. The uninstaller waits for the app to close before removing files.

If you installed with WinGet, `winget uninstall --id CyberGems.CyberSnap --exact` uses the same registered uninstaller. Settings, gallery data, and captures are kept.

### What Gets Removed
- Installed program files and installation directory
- Start Menu and desktop shortcuts
- `.csnp` file association keys
- Uninstall registry entry
- `HKCU\...\Run` startup value

### What Is Kept
- `%APPDATA%\CyberSnap` — settings, gallery data, logs (delete it manually for a full wipe; the app recreates defaults on next launch)
- Your captures/recordings folder (`%USERPROFILE%\Pictures\CyberSnap` by default)
