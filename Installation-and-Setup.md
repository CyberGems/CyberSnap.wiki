# Installation & Setup

This guide covers installing CyberSnap, first-run configuration, and keeping it up to date.

---

## System Requirements

| Requirement | Minimum |
|---|---|
| **OS** | Windows 10 (build 19041) or later, including Windows 11 |
| **Architecture** | x64, x86, or ARM64 |
| **Runtime** | None to install — the app ships self-contained |
| **Disk space** | ~100 MB plus your captures |

---

## Installation Methods

### Installer (Recommended)
1. Download `CyberSnap-Setup-{version}.exe` from [Releases](https://github.com/CyberGems/CyberSnap/releases/latest)
2. Run it (**Administrator rights required**) and follow the modern-style wizard:
   - Accept the license agreement
   - Choose the installation directory (`{autopf}\CyberSnap` by default)
   - Optional tasks: **Run at startup**, desktop shortcut, **CyberSnap Editor** desktop shortcut (`--editor`)
   - Start Menu entries (CyberSnap + CyberSnap Editor) are always created
3. Launch CyberSnap when complete

### What the Installer Does
- Copies program files to the installation directory
- Registers the `.csnp` file association (`CyberSnap.Project` → `"<exe>" "%1"`, icon from the exe)
- Creates Start Menu shortcuts (CyberSnap, CyberSnap Editor)
- Creates desktop shortcuts (only if tasked)
- Adds the startup shortcut (only if tasked; the in-app toggle uses the `HKCU\...\Run` registry value instead)
- Registers an uninstall entry (`"<exe>" --uninstall`)

### Portable ZIP (No Installer)
Releases also ship a portable ZIP:
1. Download and extract it anywhere
2. Run `CyberSnap.exe` directly

> There is **no portable mode**: settings, gallery data, and logs always live in `%APPDATA%\CyberSnap`, even for the ZIP build. The ZIP simply skips shortcuts, file associations, and startup registration.

### Windows SmartScreen

Windows may show a SmartScreen warning the first time you run the CyberSnap installer; this is expected until Windows builds enough reputation for the file. The same can appear when launching the portable build.

To continue:

1. Click **More info**.
2. Click **Run anyway**.

> This warning can also appear on the **Administrator** launch required by the installer; the bypass steps are the same.

---

## Setup Wizard

On first launch (or anytime via Settings → General → System → Setup wizard), a 5-step stepper walks you through:

1. **Appearance** — Language and visual theme
2. **Capture** — Behavior and overlays
3. **Saving** — After-capture steps and files
4. **Hotkeys** — Your shortcuts (only Area Capture is pre-bound)
5. **Ready** — Review and finish

Re-running the wizard never wipes settings made outside of it.

---

## Auto-Update

CyberSnap checks the GitHub releases feed once shortly after startup (toggle: `AutoCheckForUpdates`, on by default):

1. When an update is available, a silent toast notification appears (14 s) with a changelog peek
2. Clicking the toast opens the About window update section: changelog peek plus **View Release** (release page), **Update Now** (asks for confirmation, then downloads with progress), and **Skip this version**
3. Downloading fetches the installer asset with progress; installing asks for confirmation again before CyberSnap exits so it can be replaced
4. **Skip this version** silences that release (no toast, widget badge, or tray LED) until a newer version appears; checking manually from About always reports

> There are no channel (pre-release), interval, or auto-download options, just the on/off toggle.

### Manual Update
- About window → **Check for Updates...** (also reachable from every Help submenu)
- Or download the latest installer/ZIP from releases and run it over the existing install

---

## Auto-Start Configuration

### Enable/Disable
- **Settings → General → System → Launch on startup** (on by default)
- Or: Windows Settings → Apps → Startup → Toggle CyberSnap

### How It Works
The in-app toggle writes:
```
HKCU\Software\Microsoft\Windows\CurrentVersion\Run  →  "CyberSnap" = "<exe path>"
```
This runs CyberSnap straight into the system tray. (The installer's *Run at startup* task instead drops a shortcut in the user Startup folder.)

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
2. Find CyberSnap → **Uninstall**, or run `CyberSnap.exe --uninstall`

### What Gets Removed
- Program files (scheduled for deletion after exit)
- Start Menu and desktop shortcuts
- `.csnp` file association keys
- Uninstall registry entry
- `HKCU\...\Run` startup value

### What Is Kept
- `%APPDATA%\CyberSnap` — settings, gallery data, logs (delete it manually for a full wipe; the app recreates defaults on next launch)
- Your captures/recordings folder (`%USERPROFILE%\Pictures\CyberSnap` by default)
