**English** · [Español](OCR-and-Translation-es)

# OCR & Translation

CyberSnap includes multilingual OCR (Optical Character Recognition) powered by the Windows OCR engine, with integrated translation support. Extract text from any image and translate it to your preferred language.

---

## OCR (Text Recognition)

### How OCR Works
1. Trigger OCR capture (via hotkey or widget)
2. Select the region containing text
3. CyberSnap processes the image with Windows OCR
4. Extracted text is displayed in the OCR Result window
5. Copy, search, or translate the text

### Supported Languages
CyberSnap uses the OCR recognizer languages installed on your Windows system. The available list depends on your Windows installation and is shown in Settings, where you can also choose one manually. There are no language packs to download.

**Language auto-detection:** CyberSnap automatically selects the OCR language based on your Windows display language. You can also manually specify the language in settings.

### Result Tabs and Delivery

Repeated OCR results open as tabs in one OCR window; QR/barcode results use their own tabbed window. Each tab retains its own result content. Use the tab strip to switch between results without opening a window for every capture.

**Auto-copy** and **Show this window** are separate preferences, synchronized with Settings and the widget menu. Both can be enabled together. Disabling auto-copy keeps the result window enabled; hiding the window enables auto-copy so the result remains accessible.

### OCR Result Window
After recognition, the OCR Result window displays:
- Extracted text in an editable text box
- Options to copy, translate, or search
- A scan-line animation while processing (the selection stays visible; slower OCR runs add no extra delay)

---

## Translation

### Translation Providers
CyberSnap supports two translation services:

| Provider | Description |
|---|---|
| **Google Translate** | Translation via the Google Translate API, using your own API key from Settings → OCR |
| **MyMemory** | Free web-based translation service |

### Using Translation
1. Extract text via OCR
2. Click **Translate** in the OCR Result window
3. Select source and target languages
4. View translated text
5. Copy or save the translation

### Translation Settings
| Setting | Description |
|---|---|
| **Default provider** | Google Translate or MyMemory |
| **Source language** | Auto-detect or manual selection |
| **Target language** | Your preferred output language |

---

## Full-Text Search

CyberSnap indexes all OCR-extracted text in a local SQLite database, enabling full-text search across your entire capture history.

### Search Features
- **Search by content** — Find captures containing specific text
- **Filter by category** — Switch between the Gallery's category views (All, Images, Videos & GIFs, Text, Colors, Codes)
- **Search sources** — Choose what the search bar looks at:
  - File names
  - OCR text
  - An optional exact-match toggle

### Using Search
1. Open the Gallery (via hotkey or tray menu)
2. Type your search query in the search box
3. Results update in real-time
4. Click any result to open it in the editor

---

## Tips for Better OCR Results

1. **Higher resolution** — Larger text is recognized more accurately
2. **Good contrast** — Dark text on light background works best
3. **Straight orientation** — Avoid skewed or rotated text
4. **Clean background** — Remove noise and patterns behind text
5. **Correct language** — Set the right OCR language for your content
6. **Pre-processing** — Use the editor to crop and enhance before OCR
