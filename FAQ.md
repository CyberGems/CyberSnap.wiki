**English** · [Español](FAQ-es)

# Frequently Asked Questions

General questions about CyberSnap features, configuration, and troubleshooting.

---

## General

### What is CyberSnap?
CyberSnap is a screen capture and annotation suite for Windows with vector tools, high-speed OCR, screen recording, and a color picker, built for casual and power users (.NET 10 / WPF). It combines professional-grade capture, editing, and sharing features in a single free and open-source application.

### Is CyberSnap free?
Yes. CyberSnap is completely free and open source under the GPL-3.0-only license. There are no paid features, ads, or tracking. You can help keep it free [here](https://github.com/CyberGems/CyberSnap#%EF%B8%8F-donate).

### What Windows versions are supported?
Windows 10 (build 19041) or later, including Windows 11. The published installer and portable ZIP are x64; x86 and ARM64 are declared build targets only.

### How much disk space does CyberSnap need?
The application itself requires approximately 100 MB. Capture history and images require additional space based on your usage. You can configure retention limits.

---

## Capture

### What capture modes are supported?
- **Area** — Select any rectangular region
- **Active window** — Capture the focused window automatically
- **Full screen** — Capture the entire desktop (all monitors)
- **Scroll capture** — Automatically stitch a scrolling page into one image
- **MP4 recording** — Record screen to video
- **GIF recording** — Record screen to animated GIF

### How do I capture a specific window?
1. Trigger area capture
2. Hover over the target window; it will be highlighted
3. Click to capture just that window
4. Or use the dedicated **Active Window** hotkey

### Can I capture multiple monitors?
Yes. Full screen capture captures all monitors. You can also select regions spanning multiple monitors.

### Why is scroll capture not working on my application?
Scroll capture requires the target window to respond to scroll wheel events. Some applications (games, video players) don't support this. Try the standard area capture instead.

---

## Editing

### Can I edit captures from other applications?
Yes, in any of these ways:
- Drag and drop an image onto the CyberSnap editor
- Command line: `CyberSnap.exe --editor "path\to\image.png"`
- Open the editor and use **Open**, **Paste** or **New canvas**

### What file formats can I export to?
- **PNG** — Lossless, best quality
- **JPEG** — Smaller file size with adjustable quality
- **PDF** — Single-page document export with page options

### How do I blur sensitive information?
1. Open the capture in the editor
2. Select the **Blur** tool
3. Draw over the area you want to obscure
4. The blur is permanent once saved

---

## OCR & Translation

### What languages does OCR support?
CyberSnap uses the Windows OCR engine and the recognizer languages installed on your system. The language is picked automatically from your Windows display language, or you can set it manually in Settings.

### How accurate is OCR?
Accuracy depends on image quality. For best results:
- Use high-resolution captures
- Ensure good contrast between text and background
- Avoid skewed or rotated text
- Select the correct OCR language

### Can I translate extracted text?
Yes. After OCR, click **Translate** in the OCR Result window. CyberSnap supports Google Translate and MyMemory translation providers.

### Why is OCR not detecting any text?
- The image may not contain recognizable text
- The OCR language may not match the text language
- The image quality may be too low
- Try adjusting contrast or resolution

---

## Upload & Share

### Where can I upload captures?
- **FTP/SFTP** — Your own server
- **S3-compatible** — AWS S3, MinIO, Wasabi, Backblaze
- **ImgBB** — Free image hosting
- **Imgur** — Community sharing
- **Webhook** — Custom integrations
- **CyberSnap Share** — Built-in sharing server

### Are upload credentials secure?
Yes. Your credentials are protected with Windows DPAPI (CurrentUser scope, so only your Windows user on that machine can decrypt them) and stored locally. They never leave your machine. The built-in shared fallback keys (ImgBB, CyberSnap Share) ship as AES-GCM ciphertexts embedded in the app.

### Why did my upload fail?
Common reasons:
- Invalid credentials: Check username, password, or API key
- Network issues: Check your internet connection
- File too large: Some providers have size limits
- Server timeout: Increase the timeout in settings

### Can I use CyberSnap Share without my own server?
The default CyberSnap Share server is provided by CyberGems. For self-hosting, see the [CyberSnap Share documentation](https://github.com/CyberGems/CyberSnap/tree/main/services/cybersnap-share).

---

## Updates

### How do updates work?
CyberSnap can check for a new release shortly after startup. A floating notice shows the highlights and lets you start or cancel a download, continue in the background, or install a ready update. About displays the check result. Use the update indicator in the tray menu or widget to reopen the notice.

### Can I skip an update version?
Yes. Choose **Skip version** in the floating notice to hide the notice and update indicators for that release. A manual check in About can show the same version again.

### Can I install or update CyberSnap with WinGet?
Yes. The package identifier is `CyberGems.CyberSnap`:

- Install: `winget install --id CyberGems.CyberSnap --exact --source winget`
- Update: `winget upgrade --id CyberGems.CyberSnap --exact`
- Uninstall: `winget uninstall --id CyberGems.CyberSnap --exact`

WinGet runs the same per-user installer. For scripted installs, add `--silent --accept-package-agreements --accept-source-agreements`.

### Why does WinGet show an older version than GitHub?
Each version is reviewed by volunteer moderators before it appears in the community source. While a submission waits in the review queue, newer releases keep the queued version instead of replacing it, because a new commit would restart the review.

The feed can therefore lag behind [Releases](https://github.com/CyberGems/CyberSnap/releases/latest). Check the published version with `winget show --id CyberGems.CyberSnap --exact`, or use the latest release when you need the newest build.

---

## Troubleshooting

### Windows shows a SmartScreen warning on install
Expected for new releases until Windows builds enough reputation for the file; see [Installation & Setup](Installation-and-Setup#windows-smartscreen): click **More info**, then **Run anyway**.

### Hotkeys don't work
- Check if the hotkey conflicts with another application
- Verify hotkeys are configured in Settings
- Restart CyberSnap after changing hotkeys
- Some applications (games) may capture hotkeys exclusively

### CyberSnap doesn't start
- Use the official installer or extract the complete portable ZIP. Both include the .NET 10 Desktop Runtime and FFmpeg; no separate runtime installation is required.
- Check Windows Event Viewer for errors
- For a source build, install the .NET 10 Desktop Runtime or publish self-contained. The official per-user packages run without administrator privileges.
- Check antivirus isn't blocking the application

### Captures are black or blank
- Some applications use hardware acceleration that prevents capture
- Try disabling hardware acceleration in the target application
- On laptops, ensure the dedicated GPU is used for CyberSnap

### The Capture Widget is not visible
- Check Settings → Widget → Show widget
- The widget may be behind other always-on-top windows
- Verify the widget is docked to the correct monitor edge

### I don't see the tray icon
- Windows hides new icons behind the overflow (`^`). Drag CyberSnap onto the taskbar, or use the first-run tip's **Open Windows Settings** button
- Anytime: **Settings → General → System → Keep CyberSnap visible in the tray** opens Taskbar settings and auto-opens *"Select which icons appear on the taskbar"*
- Search `pintrayicon` in Settings search to jump straight to the row

### Why do new captures stack instead of replacing the preview?
- Since v1.13 the preview holds up to 15 captures as tabs. Switch with click or `Ctrl+Tab`, close one with `Ctrl+W`, right-click for Close / Close all / Reopen last closed tab
- The auto-close countdown only runs with a single tab

### Why don't Space/Enter reach my app while recording?
- While recording, Space/Enter are routed to the recording bar (pause/stop) so you don't accidentally click buttons in the app being recorded

### Where is Help when I need it?
- Every window menu (Settings, Gallery, Editor, Preview, Video Trimmer, OCR result, Capture Widget) has a **Help** submenu with the contextual wiki page, the CyberGems website, update check, and About

### High CPU usage during recording
- Reduce the recording quality or frame rate
- Use a smaller recording region
- Close unnecessary applications
- Use MP4 instead of GIF for longer recordings

---

## Privacy & Security

### Does CyberSnap collect any data?
CyberSnap has no telemetry. When you capture, edit, or save a screenshot locally, it stays on your PC. If you use **CyberSnap Share**, the app uploads the screenshot to create a link. On the official CyberGems service, the link expires after 48 hours. Until then, anyone with the link can view the image.

### What data is stored locally?
- Capture images and recordings
- OCR-extracted text
- Settings and preferences
- Upload credentials (encrypted)
- History database

### Can I use CyberSnap offline?
Yes. CyberSnap works fully offline for capture, editing and OCR. Only the automatic update check (on by default, can be disabled in Settings), uploads and translation use the internet.

### Privacy policy

The full per-app statement, including the list of automatic connections and how to disable them, is in [PRIVACY.md](https://github.com/CyberGems/CyberSnap/blob/main/PRIVACY.md). The suite-wide statement is at [cybergems.org/privacy](https://cybergems.org/privacy).

---

## Contributing

### How can I report a bug?
Open an issue on [GitHub Issues](https://github.com/CyberGems/CyberSnap/issues) with:
- CyberSnap version
- Windows version
- Steps to reproduce
- Expected vs actual behavior

### How can I contribute code?
1. Fork the repository
2. Create a feature branch
3. Submit a pull request
4. Describe your changes in the PR description

### How can I help with translations?
UI strings are in JSON files under `src/CyberSnap/Localization/`. Submit a PR with your translation.

### How can I donate?
See the [Donate section](https://github.com/CyberGems/CyberSnap#%EF%B8%8F-donate) on the main README.

