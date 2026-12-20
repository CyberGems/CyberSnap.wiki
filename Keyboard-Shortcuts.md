**English** · [Español](Keyboard-Shortcuts-es)

# Keyboard Shortcuts

CyberSnap combines global hotkeys with contextual keys in the capture overlay, annotation editor, preview and trimmer. Only **Alt+Shift+A** (area capture) has a factory value; the other global actions start unset and are recorded in [Settings](Settings). Capture modes are described in [Capture](Capture) and [Screen Recording](Screen-Recording).

## Keyboard shortcuts window

Press **Ctrl+/** in the annotation editor or in any standard window with the shared title bar, or choose **Keyboard shortcuts** from any **Help** menu, including **Settings**, to open the independent **CyberSnap keyboard shortcuts guide** window.

The capture overlay, its confirmation options, the tray, the floating widget and the annotation editor open the same window from their **More** or **Help** menus. The window stays open alongside other CyberSnap windows and gathers global hotkeys, capture and recording keys, editor tools, preview and gallery actions, and trimmer controls in one searchable view.

- The search field filters rows as you type, ignores case and accents, and matches tokens across group titles, actions and shortcut keys. For example, `ctrl shift s` finds Save As.
- The footer **Keyboard settings** button opens [Settings](Settings) directly on the **Hotkeys** tab.
- The capture overlay **More** menu and its confirmation **Help** menu include **Keyboard shortcuts**. The tray, widget, annotation editor and shared title-bar **Help** menus, including Settings, expose the same entry; the shared title-bar menu also shows **Ctrl+/**.
- **Esc** clears the search first and closes the window when the field is empty. Use the Close button or **Alt+F4** as well. The window is modeless and unowned, so you can move it, resize it, or keep working in other CyberSnap windows.
- Window shortcuts use one modifier plus a key. Two-modifier combinations are reserved for global hotkeys and appear only in the global group.

## Global shortcuts

| Shortcut | Action |
| --- | --- |
| **Alt+Shift+A** | Factory default for area capture. |
| **Not set by default** | Record MP4, Record GIF, From Center, Fullscreen, Active Window, Repeat last area, Scroll capture, Ruler, Color Picker, OCR, QR & Barcodes, Zoom and Pin to screen. Assign each action in [Settings](Settings). |

- Global hotkeys are registered at startup; conflicting combinations are reported in a toast instead of being silently replaced.
- **Reset** restores the area-capture default and clears the other global hotkeys.

## Capture and recording

| Shortcut | Action |
| --- | --- |
| **Esc** | Cancel the capture, recording or current overlay step. |
| **Enter** | Commit the area selection; start or stop a recording. |
| **Space** | Pause or resume a recording; activate the focused capture button. |
| **Tab** / **Shift+Tab** | Move through the capture toolbar. |
| **R** / **P** | Retry the area / toggle Preview at the confirmation step. |
| **I** / **O** / **V** / **G** / **S** / **Q** | Send the capture to Image, OCR, Video, GIF, Scroll or QR. |
| **Ctrl+Z** / **Ctrl+Y** / **Ctrl+Shift+Z** | Undo / redo an overlay annotation. |
| **[** / **]** | Decrease / increase the stroke width. |
| **Delete** / **Ctrl+D** | Delete / duplicate the selected annotation. |
| **F1–F12**, **1**, **2**, **3** | Move, Eraser, Text, Arrow, Line, Freehand, Curved arrow, Circle, Rectangle, Highlight, Step, Magnifier, Blur and Emoji tools. Configurable in Settings. |

- The capture hook keeps **Space** and **Enter** scoped to the recording overlay while a recording is active.

## Annotation editor

| Shortcut | Action |
| --- | --- |
| **Ctrl+N** / **Ctrl+O** | New canvas / open an image. |
| **Ctrl+S** / **Ctrl+Shift+S** | Save / save as. |
| **Ctrl+U** / **Ctrl+W** | Share / close the current document. |
| **Ctrl+C** / **Ctrl+Shift+C** / **Ctrl+V** | Copy selection, copy file, paste. |
| **Ctrl+A** | Select all annotations. |
| **Ctrl+Z** / **Ctrl+Y** / **Ctrl+Shift+Z** | Undo / redo. |
| **Ctrl+D** / **Delete** | Duplicate / delete the selection. |
| **Ctrl+Tab** / **Ctrl+Shift+Tab** | Cycle editor tabs. |
| **Alt+↑** / **Alt+↓** | Maximize or restore the editor / minimize it. Both gestures work in either window state, so the Minimize button keeps its hint. The editor has no frame, so Windows does not take `Win+↑` / `Win+↓` there. |
| **Ctrl+F1** | Open About from the editor title bar. Unlike the other suite windows, the editor keeps bare **F1**: here the whole F-row belongs to its tools. Settings does not accept this combination for an editor tool or view shortcut, because About always runs first. |
| **Ctrl+/** | Open the keyboard shortcuts window. |
| **Esc** | Commit or cancel inline text; dismiss the current overlay state. |
| **Space** | Temporary pan while held. Configurable in Settings. |
| **F1–F12**, **1–4** | Move, Eraser, Text, Arrow, Line, Freehand, Curved arrow, Circle, Rectangle, Highlight, Step, Magnifier, Blur, Emoji, Crop and Cut Out. Configurable in Settings. |
| **8** / **7** / **0** / **9** | Zoom in, zoom out, reset zoom and fit to view. Configurable in Settings. |
| **Ctrl+R** / **Ctrl+L** / **Alt+H** / **Alt+V** | Rotate 90° clockwise, rotate 90° counter-clockwise, flip horizontal and flip vertical. Configurable in Settings. |

- Editor zoom uses bare digits. The **Ctrl+=** / **Ctrl+-** / **Ctrl+0** / **Ctrl+1** combinations belong to the preview dialog, not the editor.
- Window-scoped shortcuts use a single modifier. Two-modifier combinations are reserved for global hotkeys.
- The rule covers shortcuts the app introduces or exposes in Settings. Chords that Windows or a platform-wide convention fixes for that exact action keep their form and are exempt: **Ctrl+Shift+S** (Save As), **Ctrl+Shift+Z** (Redo), **Ctrl+Shift+C** (copy file), **Ctrl+Shift+Tab** / **Ctrl+Shift+T** (cycle and reopen tabs) and **Ctrl+Shift+I** (DevTools). No configurable action is given such a chord.

## Preview and gallery

| Shortcut | Action |
| --- | --- |
| **Esc** / **Enter** | Close the preview. **Enter** uses the same handler as the Close button. |
| **P** | Pin or unpin the preview. |
| **Ctrl+S** / **Ctrl+Shift+S** | Save / save as. |
| **Ctrl+E** / **Ctrl+O** / **Ctrl+T** / **Ctrl+P** | Edit, open in viewer, extract text, print. |
| **Ctrl+C** | Copy the image to the clipboard. |
| **Ctrl+=** / **Ctrl+-** | Zoom in / out. |
| **Ctrl+0** / **Ctrl+1** | Toggle zoom view / actual size. |
| **Ctrl+W** | Close or discard the current preview tab. |
| **Ctrl+Tab** / **Ctrl+Shift+Tab** | Cycle preview tabs. |
| **Ctrl+C** in the Gallery | Copy the focused capture card. |

## Trimmer and results

| Shortcut | Action |
| --- | --- |
| **Space** / **K** | Play or pause. |
| **J**, **Left**, **Right**, **Shift+Left**, **Shift+Right** | Seek back one second, step by frame, or seek by one second. |
| **Home** / **End** | Jump to the start / end of the clip. |
| **I** / **O**, **Shift+I** / **Shift+O** | Set trim start/end, or seek to the start/end marker. |
| **L** / **P** / **R** | Toggle loop, precise cut or reset. |
| **Ctrl+S** / **Ctrl+T** / **Ctrl+Enter** | Save as new / trim. |
| **Esc** | Close the current trim session. |
| **Enter** / **Ctrl+Enter** in result windows | Copy the result and close. |
| **Ctrl+Shift+C** in result windows | Copy the result without closing. |

- Trim keys are ignored while a time field has focus, so you can type exact values.
