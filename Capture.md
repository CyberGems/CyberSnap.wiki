**English** · [Español](Capture-es)

# Capture

CyberSnap offers multiple capture methods to suit any scenario. All capture modes are accessible via hotkeys, the floating Capture Widget, or the system tray context menu.

---

## Capture Modes

### Area Capture
Select a rectangular region on screen to capture. The region overlay provides:
- **Crosshair guides** — Precision alignment lines that follow your cursor
- **Capture Magnifier** — Zoomed pixel view for accurate selection
- **Dimensions display** — Real-time width/height of the selected area
- **Smart window detection** — Automatically highlights windows under the cursor

**How to use:**
1. Trigger area capture (via hotkey or widget)
2. Click and drag to select the region
3. Release to enter confirmation, refine the selection or annotate, then confirm (when capture confirmation is enabled).

### Active Window Capture
Captures the currently focused window automatically. CyberSnap detects window borders precisely, including rounded corners and shadows (configurable).

### Full Screen Capture
Captures the entire virtual desktop (all monitors in a multi-monitor setup).

### Scroll Capture
Automatically scrolls a window or page and stitches multiple captures into a single tall image. The engine was optimized for speed with a direct preview handoff. Ideal for:
- Long web pages
- Documents
- Chat conversations
- Code files

**How to use:**
1. Trigger scroll capture
2. Select the region to capture
3. CyberSnap automatically scrolls and stitches the content
4. Use the preview to confirm or manually adjust overlap

### Scroll Capture Bar
- **Auto mode** (default) scrolls and stitches hands-off; **Manual mode** scrolls with the wheel, grabbing each frame with `Space`
- Mode caption, live status, Start/Stop pills, and a help button with a usage guide plus delayed control tips
- The bar hugs its content, keeps its drag position, and selections clamp to the starting monitor on multi-monitor setups

### Repeat Last Area
Re-captures the exact same region as your previous capture. Useful for:
- Monitoring changes over time
- Capturing sequential states
- Comparing before/after screenshots

---

## Capture Widget

The **Capture Widget** is a floating, always-available button on your screen that provides one-click access to all capture modes.

### Features
- **Dockable** — Snap to any screen edge
- **Primary capture tile**: a larger clickable area with a tray-style hover surface and more space above and below the capture mark.
- **Always on top** — Stays visible above other windows
- **Hover activation** — Shows full menu on hover (configurable delay)
- **Multi-monitor support**: choose **Follow active monitor** (default), **Follow cursor**, or a fixed display. Follow cursor switches displays when the pointer crosses to another screen, without an extra click or a keyboard-focus change. Following pauses while you use the panel, open its menus or drag the widget. The choice is remembered and synchronized with Settings; placement preserves the selected edge and offset at each display's DPI.
- **Customizable appearance** — Adjust size and position in settings
- **3×3 action grid**: Scrolling / MP4 / GIF, OCR / Color Picker / QR, Ruler / Zoom / Pin, with a separator between capture actions and tools. Two-line tooltips explain each action and stay above the widget.
- **Grouped More menu**: configure clipboard and result-window delivery per mode, with independent image/MP4/GIF cursor switches, scrolling-capture preview, and MP4/GIF Trimmer preferences. The menu stays synchronized with Settings and open tools.

### Configuration
- Show/hide the widget
- Set dock edge (top, bottom, left, right)
- Choose target monitor
- Adjust hover delay

---

## Capture Toolbar and Zoom

The toolbar includes OCR, Color Picker, QR, Ruler, Zoom, and Pin. Tooltips show a brief explanation and the tool's configured global shortcut, if assigned. There is no separate O/C/Q/R launcher shortcut set. Hovering capture/recording mode buttons opens their flyouts.

`Tab` / `Shift+Tab` moves through visible toolbar buttons; `Space` activates the focused button, while `Enter` confirms the capture. Annotation and confirmation controls keep their existing roles.

For enlarged captures, launch [Zoom](Standalone-Tools#zoom), frame the view with mouse panning and wheel zoom, then press `C` for a region or `Enter` for the complete view. The normal confirmation and annotation stage follows. Canceling returns to the same Zoom view; completing follows your usual capture preferences, including optional Preview.

The [Pin](Standalone-Tools#pin-to-screen) toolbar action reuses the frozen screen, then lets you select, refine, and annotate a region before opening it as a floating reference.

---

## Precision Tools

### Crosshair Guides
Horizontal and vertical lines that extend across the entire screen from your cursor position, helping you align captures with screen elements.

### Capture Magnifier
A zoomed view around your cursor showing individual pixels. The magnifier displays:
- Zoom level (configurable)
- Color code at cursor position (HEX/RGB)
- Pixel coordinates

### Window Detection
Automatically detects and highlights windows, controls, and UI elements under your cursor for precise window or element capture.

---

## Quick-Start Guide

On first area capture, a speech-bubble guide anchored to the toolbar logo explains the basics:

- Auto-shows once (remembered via `HasSeenQuickStartGuide`); click the toolbar logo anytime to reopen it
- Dismisses on `Esc`, starting a drag, switching tools, or clicking away
- The capture widget and the annotation editor each have their own matching bubble (the editor bubble also closes when focus leaves the editor)

During confirmation, click the annotation-toolbar logo or More → **Annotate and confirm** for contextual screenshot, Pin or Zoom help. Instructions follow the current stage and annotation-toolbar visibility. Pin and Zoom keep the toolbar hidden during initial region selection; normal adjustment and annotation controls return in confirmation. The dimension readout can be dragged away from the image content.

The capture widget menu, OCR/barcode scan overlays (with a scan-line animation), and every title-bar menu also include a **Help** submenu linking straight to the relevant wiki page.

---

## After Capture

After a capture completes, CyberSnap can show a [Capture Preview](Capture-Preview) dialog with zoom, actions, tabs, and auto-close countdown. New captures stack as tabs in the open preview instead of replacing it. See the [Capture Preview](Capture-Preview) page for full details.

You can also configure immediate actions:

| Action | Description |
|---|---|
| **Copy to clipboard** | Places the image on the system clipboard |
| **Open in editor** | Launches the annotation editor with the capture |
| **Open in default viewer** | Opens with your default image viewer |
| **Auto-share** | Automatically uploads to your default provider |
| **None** | Saves silently (or discards based on settings) |

---

## Capture Settings

| Setting | Description |
|---|---|
| **Default capture mode** | Which mode to use when triggering a generic capture |
| **Capture delay** | Wait time before capture (0–10 seconds) |
| **Include cursor** | Whether to include the mouse cursor in captures |
| **JPEG quality** | Compression level for JPEG captures (1–100) |
| **Max long edge** | Automatically resize images exceeding this dimension |
| **Image format** | PNG, JPEG, or BMP |
| **Crosshair** | Enable/disable crosshair guides |
| **Magnifier** | Enable/disable capture magnifier |
| **Window detection** | Enable/disable smart window detection |
