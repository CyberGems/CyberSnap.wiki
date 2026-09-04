# Gallery & History

> **About the name:** the window itself is called the **Gallery** (tray tile, widget, and menus all say *Gallery*), while **History** is the underlying store (`history.db`). This page keeps the combined title because the in-app Help menus link to `Gallery-&-History` — renaming it would break those links.

The Gallery is the searchable home for everything CyberSnap keeps: screenshots, **MP4 recordings, GIF recordings**, OCR results, barcode scans, and picked colors.

---

## History Types

| Type | Description |
|---|---|
| **Screenshots** | All captured still images |
| **Videos (MP4)** | Screen recordings, with ffmpeg-generated thumbnails |
| **GIFs** | Animated GIF recordings |
| **OCR results** | Text extracted from images (`OCR` badge) |
| **Barcodes/QR** | Scanned codes and their content (`QR` badge) |
| **Colors** | Colors picked with the Color Picker tool (`CLR` badge) |

---

## Gallery Interface

### Category Selector
A dropdown switches between views:
- **All** — unified feed of every kind with per-card badges, infinite scroll
- **Images** — screenshots only, with the image-search box
- **Videos & GIFs** — recordings only (see below)
- Text / code / color views for OCR results, scans, and picked colors

### Cards and Badges
- Thumbnail, capture time (relative, e.g. "2h ago"), and a kind badge (`VID` pink for video, `GIF`, `OCR`, `QR`, `CLR`)
- Videos and GIFs carry a **play overlay**; video thumbnails are extracted with ffmpeg (480 px wide) with a placeholder while generating
- **Multi-select** with Ctrl+click / Shift+click; batch copy, delete, and export
- **Right-click any card** for its context menu (actions depend on kind)

### Search Bar and Auto-Pruning
- The title-bar burger menu toggles the **Search bar** and the **Auto-Pruning** controls on/off
- Image search offers **Name / OCR / Exact** chips plus a **Refresh index** button with progress
- The same burger menu holds a **Help** submenu → *Wiki: Gallery & History...*, website, update check, About

---

## Videos & GIFs

Recordings are first-class citizens in the Gallery — the old page simply forgot them.

- Empty state reads *"No videos or GIFs yet — Recordings and GIF captures will appear here."*
- **Default click** on a video/GIF opens it in the **Video & GIF Trimmer** (configurable via the same click-action setting as images)
- Card menu extras for recordings:
  - **Video & GIF Trimmer** — reopen the trimmer for that file
  - **Copy** — *"Video copied to clipboard" / "GIF copied to clipboard"*
  - **Open** — play with the system default app
  - **Show in folder**, **Delete** as usual

See [Screen Recording](Screen-Recording) for capture and trimming.

---

## Search

### Full-Text Search
Search across all indexed content:
- OCR-extracted text
- Barcode/QR content
- File names and paths
- Custom metadata

### Filter Options
| Filter | Description |
|---|---|
| **Date range** | Today, yesterday, last 7/30/90 days, custom |
| **Type** | Screenshots, videos & GIFs, OCR, barcodes, colors |
| **Source** | Capture mode used |
| **Size** | File size range |

---

## Actions on Captures

### Click Action
Configure what happens when you click a capture in the Gallery (Settings → History):

| Action | Description |
|---|---|
| **Open in editor** | Launch the annotation editor (images) / trimmer (videos & GIFs) |
| **Copy to clipboard** | Copy the image, video, or GIF to clipboard |
| **Open in default viewer** | Open with your image viewer / video player |
| **Open containing folder** | Show the file in Explorer |
| **Upload** | Share via configured provider |
| **Delete** | Remove from history and disk |

### Card Context Menu (Selection)
Beyond the click action, right-click offers: **Open**, **Open in editor** (images), **Share to…** (upload providers), **Open with…** (Word / PowerPoint / Excel when installed, plus a system picker), **Extract text** (run OCR on an image), **View extracted text** (OCR cards), **Copy**, **Show in folder**, **Delete**.

### Batch Actions
- Select multiple captures (Ctrl+click, Shift+click)
- Copy, delete, or export multiple items at once

---

## History Retention

Configure how long captures are retained (the Gallery's auto-pruning controls mirror Settings → History):

| Option | Description |
|---|---|
| **Never** | Keep all captures indefinitely |
| **1 day** | Auto-delete captures older than 1 day |
| **7 days** | Auto-delete captures older than 7 days |
| **30 days** | Auto-delete captures older than 30 days |
| **90 days** | Auto-delete captures older than 90 days |

### Storage Limits
- Set a maximum number of captures to retain
- Configure maximum total storage size
- Option to auto-cleanup when limits are reached

---

## Data Storage

All history data is stored locally in a SQLite database:
- **Location:** `%LOCALAPPDATA%\CyberSnap\history.db`
- **Images:** Stored in the configured captures folder (`%USERPROFILE%\Pictures\CyberSnap\`)
- **Recordings:** Stored in the configured videos folder (`%USERPROFILE%\Videos\CyberSnap\`)
- **Index:** Full-text search index for fast queries

No data is sent to external servers unless you explicitly upload a capture.
