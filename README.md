# Search+

**Search+** is an ultra-fast, lightweight Windows file search utility written in Rust (`~30–80 MB` idle/tray RAM footprint across 1M+ files, `~170 MB` active). Powered by direct NTFS Master File Table (MFT) indexing, fast FAT32/exFAT directory scanning, and a hardware-accelerated Fluent Glass UI, it searches millions of files instantaneously with live media previews and deep customization.

---

![Search+ Main Interface (English)](assets/search-english-details.png)

| Persian (RTL) Interface | Settings & Appearance Tabs |
| :---: | :---: |
| ![Persian RTL Search](assets/search-persian-rtl.png) | ![Settings & Themes](assets/settings.gif) |

### Thumbnail Grid & Live Media Previews

[![Watch Thumbnail Grid Demo](assets/search-english-details.png)](https://github.com)

---

## Key Features

### Instant Indexing & Smart Drive Detection
* **Direct NTFS MFT Scanning:** Indexes millions of files across all drives (`ALL`) or custom folders in seconds, with local caching (`index.bin`) for instant startup.
* **Removable & USB Drive Support:** Automatically detects newly connected drives with a one-click rescan prompt, hides disconnected drives without losing cached entries, and supports FAT32/exFAT flash drives alongside NTFS volumes.
* **Real-Time USN Journal Watcher:** Tracks file creations, renames, and deletions live in the background—scoped cleanly to your active drive or folder filter.
* **Quick Category, Size & Date Filters:** Filter instantly by filename, wildcards (`*`, `?`), regular expressions, case sensitivity, file category (**Files**, **Folders**, **Images**, **Videos**, **Audio**, **Docs**, **Archives**, **Apps**), file size (`1 MB` up to `200 GB`), or date range.

### Flexible Views & Smooth Zoom
* **6 View Modes:** Switch seamlessly between **Details (Table)**, **Medium Icons**, **Large Icons**, **Extra Large Icons**, **Thumbnail Grid**, and **Extra Large Grid**.
* **Continuous `Ctrl + Scroll` Zoom:** Smoothly zoom from compact table rows all the way up to **512 px** hardware-accelerated image, SVG, and video previews.
* **Proportional Auto-Fit Grid:** Thumbnail cards maintain clean proportions across any monitor size and automatically release texture memory when returning to Details view.
* **Explorer Tree & Preview Pane:** Browse folders alongside search results and inspect images, videos, SVGs, and file metadata in the built-in preview pane.

### Native Windows 11 Integration & Low Resource Footprint
* **Windows 11 Shell Context Menu:** Native **Open in Search+** right-click integration in Windows File Explorer, plus full multi-selection (`Ctrl` / `Shift`), inline `F2` rename, `Ctrl+C` / `Ctrl+X` clipboard badges (`COPIED` / `CUT`), and drag-and-drop to other apps.
* **Smart Memory Management:** Automatically trims inactive memory after 30 seconds of idle and drops to **~30–75 MB RAM with 0% CPU** when minimized to the system tray—with zero SSD wear.

### Modern Fluent Glass & Bilingual RTL UI
* **5 Appearance Styles:** Choose from **Black**, **Dark**, **Gray**, **Light**, or **Glass** (Windows DWM transparency with adjustable tint color and opacity).
* **Custom Accents, Fonts & DPI Scaling:** Pick from preset or custom RGB accent colors, adjust interface scaling (`50%–200%` or `Ctrl + / -`), and choose any installed system font.
* **Full Bilingual & RTL Support:** Built-in **English (US)** and **Persian (فارسی)** localization with automatic Right-to-Left (RTL) layout mirroring.

---

## Installation

1. Go to the [**Releases**](https://github.com) page.
2. Download the latest **`Search+_Setup.exe`** installer.
3. Run the installer and launch **Search+**.

*(Tip: Run Search+ as Administrator if you want direct NTFS MFT and USN journal acceleration.)*

---

## Keyboard & Mouse Shortcuts

| Shortcut | Action |
| :--- | :--- |
| `Ctrl + Scroll` | Zoom continuously between Details table and `512 px` icon/thumbnail previews |
| `Middle-Click + Drag` | Pan smoothly anywhere across the results table or thumbnail grid |
| `Ctrl + Numpad +` / `-` | Increase or decrease interface DPI scale |
| `F2` | Rename selected file or folder inline (Details & Grid views) |
| `Ctrl + C` / `Ctrl + X` | Copy or cut selected items with `COPIED` / `CUT` visual badges |
| `Delete` | Move selected items to Recycle Bin (`Shift + Delete` for permanent delete) |
| `Double-Click` / `Enter` | Open selected file or folder |
| `Right-Click` | Open native Windows Explorer context menu |
| `Ctrl + Click` / `Shift + Click` | Multi-select files and folders |

---

## System Requirements
* **OS:** Windows 10 (build 1903+) or Windows 11 (64-bit)
* **Permissions:** Standard user supported; Administrator privileges recommended for direct NTFS MFT drive indexing
