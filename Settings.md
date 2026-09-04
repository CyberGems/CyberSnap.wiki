# Settings

CyberSnap provides extensive configuration options accessible through the Settings window. Settings are organized into categories for easy navigation.

---

## Settings Categories

### General
| Setting | Description |
|---|---|
| **Language** | UI language (29 options, English + Spanish fully completed; Spanish is the secondary locale reference) |
| **Theme** | Light, Dark, System, Grayscale |
| **UI scale** | Interface scaling (1.0x – 1.4x) |
| **Start with Windows** | Auto-launch at sign-in |
| **Keep CyberSnap visible in the tray** | Action button: opens Windows Taskbar settings and auto-opens *"Select which icons appear on the taskbar"* so you can pin the icon out of the overflow (`^`) |
| **Check for updates** | Automatic update checking |
| **Show setup wizard** | Re-run the first-run wizard |

> Tip: every Settings title-bar/burger menu has a **Help** submenu — *Wiki: Settings...*, CyberGems website, *Check for Updates...*, *About CyberSnap...*. The Gallery, Editor, Capture Preview, Video Trimmer, OCR result, and Capture Widget menus have matching contextual wiki links.

---

### Hotkeys

All capture and tool actions are bound to configurable global hotkeys. CyberSnap includes conflict detection to warn if a hotkey is already in use.

| Action | Description |
|---|---|
| **Capture area** | Start area selection |
| **Repeat last area** | Re-capture previous region |
| **Active window** | Capture focused window |
| **Full screen** | Capture entire desktop |
| **Scroll capture** | Start scroll capture |
| **Record MP4** | Start MP4 recording |
| **Record GIF** | Start GIF recording |
| **OCR** | Start OCR capture |
| **Color picker** | Activate color picker |
| **Barcode scan** | Start barcode scanner |
| **Ruler** | Activate on-screen ruler |
| **Gallery** | Open history gallery |

**Hotkey configuration:**
- Modifier keys: Ctrl, Alt, Shift, Win
- Virtual key: Any standard key
- Conflict detection: Warns on duplicate bindings

---

### Capture

| Setting | Description |
|---|---|
| **Default capture mode** | Mode used for generic capture trigger |
| **Capture delay** | Delay before capture (0–10 seconds) |
| **Include cursor** | Show mouse cursor in captures |
| **Crosshair guides** | Show alignment crosshairs |
| **Magnifier** | Show capture magnifier |
| **Window detection** | Smart window/element detection |
| **Image format** | PNG, JPEG, or BMP |
| **JPEG quality** | Compression level (1–100) |
| **Max long edge** | Auto-resize if exceeded |

---

### After Capture

| Setting | Description |
|---|---|
| **Action** | Copy, preview, open editor, open viewer, auto-share, none |
| **Auto-open editor** | Launch editor after capture |
| **Auto-share** | Upload to default provider |
| **Preview timeout** | Duration for floating preview |

---

### Recording

| Setting | Description |
|---|---|
| **Format** | MP4 or GIF |
| **Quality** | Original, 1080p, 720p, 480p |
| **Frame rate** | 15, 24, 30, 60 FPS |
| **Capture cursor** | Show cursor in recordings |
| **Highlight clicks** | Visual click indicator |
| **Audio source** | None, desktop, microphone, both |

---

### Editor

| Setting | Description |
|---|---|
| **Auto-open after capture** | Launch editor automatically |
| **Fit to window** | Auto-zoom to fit canvas |
| **Pan lock** | Lock objects in pan mode |
| **Show rulers** | Display canvas rulers |
| **Show coordinates** | Display cursor position |
| **Show hints** | Show tooltips |
| **Undo limit** | History depth (1–200) |
| **Default export format** | PNG, JPEG, or BMP |

---

### Upload

| Setting | Description |
|---|---|
| **Default provider** | Quick-share destination |
| **Image format** | PNG or JPEG for upload |
| **JPEG quality** | Upload compression (1–100) |
| **Resize before upload** | Max dimensions |
| **Timeout** | Upload timeout |
| **Retry attempts** | Retries on failure |
| **Post-upload action** | Copy URL, open browser, notify |

---

### History

| Setting | Description |
|---|---|
| **Save captures** | Enable/disable history |
| **Retention period** | Never, 1, 7, 30, 90 days |
| **Max captures** | Limit total number |
| **Max storage** | Limit total disk usage |
| **Search sources** | OCR, barcodes, filenames, tags |
| **Click action** | Default action on click |

---

### Appearance

| Setting | Description |
|---|---|
| **Theme** | Light, Dark, System, Grayscale |
| **UI scale** | 1.0x – 1.4x |
| **Language** | 29 language options |

---

### Widget

| Setting | Description |
|---|---|
| **Show widget** | Display floating capture widget |
| **Always on top** | Widget stays above other windows |
| **Dock edge** | Top, bottom, left, right |
| **Monitor** | Target display |
| **Hover delay** | Delay before showing menu |

---

### Notifications (Notifications Tab)

| Setting | Description |
|---|---|
| **Master toggle** | Enable/disable all toasts |
| **System notifications** | Brief text-only status messages (needs master on) |
| **Celebrations** | Achievement celebration toasts |
| **Position** | Toast corner/edge (default TopCenter) |
| **Monitor** | Auto/Follow or a fixed monitor |
| **Capture / system duration** | How long each toast kind stays visible (2.5 s / 4.0 s) |
| **Fade-out** | Fade-out animation length (1.0 s) |
| **Preview click action** | Left-click on toast preview body (editor, viewer, copy, save, Gallery, close) |
| **Quiet hours** | Mute non-error toasts on a schedule (22:00–07:00 default) |

---

### Sounds

| Setting | Description |
|---|---|
| **Master switch** | All-sounds-on toggle (flips off automatically when every event is muted) |
| **Per-event cards** | Mute toggle, play preview, browse for a custom `MP3`/`WAV`, reset to *Built-in* |
| **Reset all** | Clear every custom file and unmute everything |

Events: Startup, Capture, Color picker, OCR Text, QR / Barcode scan, Recording start, Recording stop, Upload / Share, Achievement, System notification, Capture preview, Error.

---

### Achievements

| Setting | Description |
|---|---|
| **Enable achievements** | Track milestones and streaks |
| **Show celebration** | Display achievement notifications |
| **View achievements** | Open achievement gallery |

---

## Importing and Exporting Settings

Settings can be exported to a file for backup or transfer:
1. Go to Settings → General
2. Click **Export Settings**
3. Choose a save location

To import:
1. Go to Settings → General
2. Click **Import Settings**
3. Select the settings file

---

## Resetting Settings

To restore all settings to defaults:
1. Go to Settings → General
2. Click **Reset to Defaults**
3. Confirm the reset

> ⚠️ This cannot be undone. Export your settings first if you want to keep them.
