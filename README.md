# Search+

**Search+** is a fast, lightweight (+350MB RAM USAGE) Windows file search utility written in Rust. Powered by direct NTFS Master File Table (MFT) indexing and a hardware-accelerated Fluent UI, it searches millions of files instantaneously while offering live media previews and deep customization.

---
## Screenshots

## Screenshots

![Search+ Main Interface](assets/search-english-details.png)

| Thumbnail Grid View | Persian (RTL) Interface |
| :---: | :---: |
| ![Thumbnail Grid](assets/search-thumbnail-grid.png) | ![Persian RTL Search](assets/search-persian-rtl.png) |

| Settings & Themes (English) | Settings & Themes (Persian RTL) |
| :---: | :---: |
| ![English Settings](assets/settings-english.png) | ![Persian Settings](assets/settings-persian-rtl.png) |

### Instant Indexing & Search
* **Direct NTFS MFT Scanning:** Indexes millions of files across all drives (`ALL`) or custom folders in seconds, with automatic local caching for instant startup.
* **Real-Time Filtering:** Filter instantly by filename, wildcards (`*`, `?`), regular expressions, or case sensitivity with live keyword highlighting.
* **Quick Category & Size Filters:** Filter results with one click across **Files**, **Folders**, **Images**, **Videos**, **Audio**, **Docs**, **Archives**, and **Apps**, or set a minimum file size threshold (`1 MB` up to `200 GB`).

### Flexible Views & Smooth Zoom
* **6 View Modes:** Switch seamlessly between **Details (Table)**, **Medium Icons**, **Large Icons**, **Extra Large Icons**, **Thumbnail Grid**, and **Extra Large Grid**.
* **Continuous `Ctrl + Scroll` Zoom:** Smoothly zoom from compact table rows all the way up to **512 px** high-resolution image, SVG, and video previews.
* **Smart Auto-Fit Layout:** Columns and thumbnail cards automatically scale to fit your window width as you resize.
* **Native Windows Integration:** Supports multi-selection (`Ctrl` / `Shift`), a built-in preview pane, and the native Windows right-click shell context menu.

### Modern Fluent & Glass Customization
* **5 Appearance Styles:** Choose from **Black**, **Dark**, **Gray**, **Light**, or **Glass** (Windows DWM transparency with adjustable tint color and opacity).
* **Custom Accent Colors & Fonts:** Pick from preset accent themes or any custom RGB accent, adjust interface DPI scaling (`50%–200%` or `Ctrl + / -`), and select any installed system font.
* **Full Bilingual & RTL Support:** Built-in **English (US)** and **Persian (فارسی)** localization with automatic Right-to-Left (RTL) layout mirroring.
* **System Tray & Startup:** Run silently in the background with **Launch at Windows Startup**, **Start Minimized to System Tray**, **Compact Mode**, and **Always on Top**.

---

## Installation

1. Go to the [**Releases**](https://github.com/3RUC3L33/Search_Plus/Releases) page.
2. Download the latest **`SearchPlus_Setup.exe`** installer.
3. Run the installer and launch **Search+**.

---

## Keyboard & Mouse Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Scroll` | Zoom continuously between Details table and `512 px` icon/thumbnail previews |
| `Ctrl + Numpad +` / `-` | Increase or decrease interface DPI scale |
| `Double-Click` | Open selected file or folder |
| `Right-Click` | Open native Windows Explorer context menu |
| `Ctrl + Click` / `Shift + Click` | Multi-select files and folders |

---

## System Requirements
* **OS:** Windows 10 or Windows 11 (64-bit)
* **Permissions:** Administrator privileges recommended for direct NTFS MFT drive indexing
