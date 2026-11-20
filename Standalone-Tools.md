**English** · [Español](Standalone-Tools-es)

# Tools

CyberSnap includes **OCR**, **Color Picker**, **QR & Barcodes**, **Ruler**, **Zoom**, and **Pin to Screen**. Launch them from the tray, widget, capture bar, or a configurable global shortcut. Each tool has one shortcut assignment under Settings → Hotkeys → Tools, unassigned by default; the capture bar shows that same assignment.

The Color Picker, Ruler, Barcode / QR Scanner, and OCR tools all start as fullscreen overlays.

- An instruction banner explains the gesture, and **right-click or `Esc`** closes the overlay.
- The Color Picker and the Barcode / QR Scanner then hand off to a dedicated result window (the Color Detail window and the QR Result window respectively), each with the suite's standard title bar: an accent badge, a **More** menu, and in-window toggles.

---

## Color Picker

Samples any pixel on your screen with a live magnifier.

### How to Use
1. Trigger the Color Picker (via hotkey, tray, widget, or capture overlay)
2. A magnifier follows your cursor showing a zoomed 11×11 pixel grid with crosshair
3. Left-click to sample the pixel under the cursor
4. The `HEX` value (e.g. `#00F2FF`) is copied to the clipboard, saved to color history, and shown in a toast with a color swatch plus `R / G / B` values
5. Right-click or `Esc` to cancel

### Notes
- The magnifier samples the live screen (~30 ms refresh)
- Picked colors appear in Gallery history alongside captures

### Color Detail Window (Optional)
Instead of just the toast, an optional detail window can open after each pick. It uses the standard suite title bar (accent badge, **More** menu) and keeps its settings in a collapsible **Advanced options** section:
- HEX/RGB/HSL rows with per-row copy, contrast info, and favorite-format preview
- Recent swatches and pick-another-color from screen
- Options: **Auto-copy**, **Include # in HEX**, **Show this window**, **Favorite format**

The title-bar **More** menu carries the color-picker actions: expand/collapse **Advanced options** and **Pick another color...** (back to the screen).

---

## Ruler

Measures pixel distances on a frozen screenshot of your monitors.

### How to Use
1. Trigger the Ruler (via hotkey, tray, widget, or capture overlay)
2. The screen freezes; **click and drag** to draw a measurement
3. The chip on the measurement shows the pixel distance (plus width × height for the span)
4. Draw again to add more measurements, or drag a committed ruler to **move** it / drag its ends to **resize** it
5. Hold **Shift** while dragging to constrain the angle (45° snap)
6. Right-click or `Esc` to close; the chip also has close/exit buttons

### Context Menu (Right-Click)
| Item | Action |
|---|---|
| **New ruler** | Start another measurement |
| **Delete ruler** | Remove the ruler under the cursor |
| **Capture current screen (`Enter`)** | Capture the screen(s) with measurements burned in |

### Settings
| Setting | Description |
|---|---|
| **Capture all screens** (`RulerCaptureAllScreens`) | When `Enter`-capturing on multi-monitor: all screens vs. only the screen(s) the ruler occupies |
| **Enable context menu** (`RulerContextMenuEnabled`) | When off, right-click exits the ruler instead of showing the menu |

---

## Barcode / QR Scanner

Decodes barcodes and QR codes from your screen.

### How to Use
1. Trigger the Scanner (via hotkey, tray, widget, or capture overlay)
2. A dimmed screenshot overlay appears; drag a rectangle around the code
3. CyberSnap decodes the content in the background with a scan-line animation
4. The result opens in the standalone **QR Result window**

### How to Use (On Capture)
1. Take a screenshot containing a barcode
2. The scanner automatically detects and decodes any codes
3. Results appear alongside the capture

### Supported Code Types
| Type | Description |
|---|---|
| **QR Code** | 2D matrix code |
| **Code 128** | High-density linear code |
| **Code 39** | Alphanumeric linear code |
| **EAN-13 / EAN-8** | Retail product codes |
| **UPC-A / UPC-E** | Universal product codes |
| **Data Matrix** | 2D matrix code |
| **PDF417** | Stacked linear 2D code |
| **Aztec** | 2D matrix code |
| **ITF (Interleaved 2 of 5)** | Numeric linear code |

### Result Actions
After decoding, you can:
- **Copy** the decoded text to clipboard
- **Open URL** — If the content is a URL, open it in browser
- **Search** — Search the decoded text on the web
- **Save** — Save the result to history

Results open in the standalone **QR Result window**, with a scan-line animation during decoding.

---

## OCR

Extracts text from any screen region without taking a screenshot first. Full documentation lives on the [OCR & Translation](OCR-and-Translation) page.

### How to Use
1. Trigger OCR (via its configured hotkey, tray, widget, or capture overlay)
2. A dimmed screenshot overlay appears; drag a rectangle around the text (smart window detection can suggest the region)
3. Windows OCR extracts the text in the background with a scan-line animation; the selection stays visible while processing
4. The result opens in the **OCR Result window**: editable text and copy / translate / search actions

### Notes
- The overlay context menu, OCR result footer, and Settings share the independent `OcrAutoCopyToClipboard` preference. Other result types keep their own auto-copy choices. Turning auto-copy off enables the OCR result window.
- OCR language auto-follows your Windows display language (`OcrLanguageTag = auto`), or set it manually, see [OCR & Translation](OCR-and-Translation)

---

## Zoom

Freeze the monitor under the pointer and enlarge small details without switching apps. Launch Zoom from the tray, widget, capture bar, or its optional global shortcut.

1. Zoom starts at **2×** by default. Move the mouse to pan; use the wheel or `+` / `-` to change magnification between **1.25× and 4×**.
2. Press `C` or your configured area-capture hotkey to select a region. Press `Enter` to open confirmation with the entire enlarged view selected.
3. Refine the selection or annotate with the normal capture toolbar, then confirm. Saving, clipboard, Editor, Gallery, and optional Preview follow your capture preferences.
4. Canceling selection or confirmation returns to the same Zoom level and framing. `Esc` or right-click exits Zoom.

`Ctrl+C` copies the current view and `Ctrl+S` saves it directly. Settings → Tools → Zoom controls initial magnification, smoothing, animation, and the optional help bar (on by default).

---

## Pin to Screen

Keep one or more temporary image references visible while working. Launch **Pin** from the tray, widget, capture bar, or its optional global shortcut. Choose a region, clipboard image, or image file; Preview and Gallery can also send images to Pin.

- Region capture uses normal selection, confirmation, and annotations. From the capture bar, Pin reuses the frozen screen image.
- The source chooser dims the desktop by **40%**, centers on the selected monitor at its DPI scale, and gives subtle feedback when you click outside. Clipboard import is disabled when no image is available; its tooltip explains why.
- Drag a reference across monitors. Image scale refers to image pixels, so changing monitor DPI does not change the selected zoom.
- Hover for **Copy**, **More**, and **Close**. Right-click opens the full menu, including save, Editor, opacity, reset, and **Pin settings...**; menus stay on the reference's monitor.

| Control | Action |
|---|---|
| Wheel or `+` / `-` | Change zoom in 10% steps |
| `Ctrl` + wheel or `Ctrl` + `+` / `-` | Change opacity in 10% steps (10–100%) |
| `Ctrl+C` | Copy the original image |
| `Ctrl+S` | Save the original image |
| Middle-click or `0` | Reset zoom to 100% and opacity to 100% |
| `Esc` | Close the focused reference |
| `Shift+F10` or Menu key | Open the context menu |

Settings → Tools → Pin controls initial scale, smooth scaling, always on top, inclusion in captures, **Window shadow**, and **Image border**. Shadow and border are **on by default** and update references already open. The hover outline remains visible when the regular border is disabled. References and their shadows are excluded from captures by default.

References are temporary: opening one does not automatically save it in Gallery, and closing it does not retain a Pin session. Use Save when you want to keep a file.

---

## Tool Settings & Hotkeys

| Setting | Location | Description |
|---|---|---|
| **Tool hotkeys** | Settings → Hotkeys → Tools | One global assignment per tool, also used by the capture bar; no duplicate local O/C/Q/R launchers |
| **Ruler: capture all screens** | Settings → Tools → Ruler | `Enter`-capture scope on multi-monitor setups |
| **Ruler: context menu** | Settings → Tools → Ruler | Right-click shows menu vs. exits |
| **OCR: auto-copy** | Overlay context menu + Settings | Copy recognized text automatically |

During capture, `Tab` / `Shift+Tab` navigates visible toolbar buttons and `Space` activates the focused button, while `Enter` confirms the capture. Annotation shortcuts and confirmation controls retain their stage-specific roles.
