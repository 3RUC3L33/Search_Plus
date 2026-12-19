<a id="english"></a>
<p align="right">
  <a href="#english">🇺🇸 <b>English</b></a> &nbsp;|&nbsp; <a href="#persian">🇮🇷 <b>فارسی</b></a>
</p>

# Search+

**Search+** is an ultra-fast, lightweight Windows file search utility written in Rust (`~30–75 MB` flat idle/tray RAM footprint across 1M+ files, `~170 MB` active). Powered by direct NTFS Master File Table (MFT) indexing, fast FAT32/exFAT directory scanning, DWM-cloaked instant window reveal, and a hardware-accelerated Fluent Glass UI, it searches millions of files instantaneously with live media previews and deep customization.

---

![Search+ Main Interface (English)](assets/search-english-details.png)

| Persian (RTL) Interface | Settings & Appearance Tabs |
| :---: | :---: |
| ![Persian RTL Search](assets/search-persian-rtl.png) | ![Settings & Themes](assets/settings.gif) |

### Thumbnail Grid & Live Media Previews

https://github.com/user-attachments/assets/98166232-f0da-49d2-b548-23ea29d5dc24

---

## Key Features

### Instant Indexing & Smart Drive Detection
* **Direct NTFS MFT Scanning:** Indexes millions of files across all drives (`ALL`) or custom folders in seconds, with streaming 64 KB local caching (`index.bin`) for instant startup.
* **Removable & USB Drive Support:** Automatically detects newly connected drives with a one-click rescan prompt, hides disconnected drives without losing cached entries, and supports FAT32/exFAT flash drives alongside NTFS volumes.
* **Real-Time USN Journal Watcher:** Tracks file creations, renames, and deletions live in the background—scoped cleanly to your active drive or folder filter.
* **Quick Category, Size & Date Filters:** Filter instantly by filename, wildcards (`*`, `?`), regular expressions, case sensitivity, file category (**Files**, **Folders**, **Images**, **Videos**, **Audio**, **Docs**, **Archives**, **Apps**), file size (`1 MB` up to `200 GB`), or date range.

### Flexible Views & Smooth Zoom
* **6 View Modes:** Switch seamlessly between **Details (Table)**, **Medium Icons**, **Large Icons**, **Extra Large Icons**, **Thumbnail Grid**, and **Extra Large Grid**.
* **Continuous `Ctrl + Scroll` Zoom:** Smoothly zoom from compact table rows all the way up to **512 px** hardware-accelerated image, SVG, and video previews.
* **Proportional Auto-Fit Grid:** Thumbnail cards maintain clean proportions across any monitor size and automatically release texture memory when returning to Details view.
* **Explorer Tree & Preview Pane:** Browse folders alongside search results and inspect images, videos, SVGs, and file metadata in the built-in preview pane.

### Native Windows 11 Integration & Flat Tray Memory
* **Windows 11 Shell Context Menu:** Native **Search+** right-click integration in Windows File Explorer, plus full multi-selection (`Ctrl` / `Shift`), inline `F2` rename, `Ctrl+C` / `Ctrl+X` clipboard badges (`COPIED` / `CUT`), and drag-and-drop to other apps.
* **Blank-Free DWM Tray Restore (`DWMWA_CLOAK`):** Restores instantly from the system tray, desktop shortcut, or pinned taskbar only after the full UI frame is rendered—eliminating blank grey window flashes.
* **Flat Tray RAM & Zero SSD Wear:** Streams cache saves directly in 64 KB chunks without large temporary heap allocations, staying flat at **~30–75 MB RAM with 0% CPU** when minimized to the system tray.

### Modern Fluent Glass & Bilingual RTL UI
* **5 Appearance Styles:** Choose from **Black**, **Dark**, **Gray**, **Light**, or **Glass** (Windows DWM transparency with adjustable tint color and opacity).
* **Custom Accents, Fonts & DPI Scaling:** Pick from preset or custom RGB accent colors, adjust interface scaling (`50%–200%` or `Ctrl + / -`), and choose any installed system font.
* **Full Bilingual & RTL Support:** Built-in **English (US)** and **Persian (فارسی)** localization with automatic Right-to-Left (RTL) layout mirroring, smooth cubic ease-out bar transitions, and a bilingual **Donate / حمایت** dialog.

---

## Installation

1. Go to the [**Releases**](https://github.com/3RUC3L33/Search_Plus/releases/) page.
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
| `Ctrl + S` / `Ctrl + ,` | Open or close Settings |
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
---
---

<a id="persian"></a>
<p align="left">
  <a href="#english">🇺🇸 <b>English</b></a> &nbsp;|&nbsp; <a href="#persian">🇮🇷 <b>فارسی</b></a>
</p>

<div dir="rtl">

# +Search

<p dir="rtl">
  <b dir="ltr">Search+</b> یک ابزار جستجوی فوق‌سریع و سبک فایل برای ویندوز است که با زبان <span dir="ltr">Rust</span> نوشته شده است (مصرف ثابت رم حدود <code>۳۰ تا ۷۵ مگابایت</code> در حالت آماده یا سیستم‌تری برای بیش از ۱ میلیون فایل و حدود <code>۱۷۰ مگابایت</code> در حالت فعال). این برنامه با ایندکس‌سازی مستقیم جدول اصلی فایل‌های <span dir="ltr">NTFS (MFT)</span>، اسکن سریع درایوهای <span dir="ltr">FAT32/exFAT</span>، نمایش فوری پنجره با <span dir="ltr">DWM</span> بدون صفحه خالی و رابط کاربری مدرن <span dir="ltr">Fluent Glass</span> با شتاب‌دهی سخت‌افزاری، میلیون‌ها فایل را در کسری از ثانیه همراه با پیش‌نمایش زنده رسانه و شخصی‌سازی عمیق جستجو می‌کند.
</p>

---

![رابط کاربری فارسی راست‌به‌چپ Search+](assets/search-persian-rtl.png)

| رابط کاربری انگلیسی | بخش‌های تنظیمات و شخصی‌سازی |
| :---: | :---: |
| ![رابط کاربری انگلیسی](assets/search-english-details.png) | ![تنظیمات و تم‌ها](assets/settings.gif) |

### نمای شبکه‌ای تصاویر و پیش‌نمایش زنده رسانه

</div>

https://github.com/user-attachments/assets/98166232-f0da-49d2-b548-23ea29d5dc24

<div dir="rtl">

---

## ویژگی‌های کلیدی

### ایندکس‌سازی فوری و تشخیص هوشمند درایوها
* **اسکن مستقیم NTFS MFT:** ایندکس‌سازی میلیون‌ها فایل در تمامی درایوها (`ALL`) یا پوشه‌های دلخواه در چند ثانیه، همراه با ذخیره‌سازی جریانی کش محلی (`index.bin`) برای اجرای فوری برنامه.
* **پشتیبانی از حافظه‌های جانبی و فلش USB:** تشخیص خودکار درایوهای جدید متصل‌شده با اعلان اسکن مجدد، مخفی‌سازی خودکار درایوهای جداشده بدون از دست رفتن اطلاعات کش، و پشتیبانی از درایوهای FAT32/exFAT در کنار NTFS.
* **پایش لحظه‌ای تغییرات (USN Journal Watcher):** ثبت آنی ایجاد، تغییر نام و حذف فایل‌ها در پس‌زمینه متناسب با درایو یا پوشه انتخاب‌شده.
* **فیلترهای سریع دسته‌بندی، حجم و تاریخ:** فیلتر کردن فوری بر اساس نام فایل، کاراکترهای جایگزین (`*` و `?`)، عبارات باقاعده (Regex)، حساسیت به حروف بزرگ و کوچک، دسته‌بندی فایل‌ها (**فایل‌ها**، **پوشه‌ها**، **تصاویر**، **ویدیوها**، **صوتی**، **اسناد**، **فشرده** و **برنامه‌ها**)، حجم فایل (`۱ مگابایت` تا `۲۰۰ گیگابایت`) و تاریخ.

### نماهای متنوع و بزرگ‌نمایی روان
* **۶ حالت نمایش مختلف:** جابه‌جایی سریع میان **جزئیات (جدول)**، **آیکون‌های متوسط**، **آیکون‌های بزرگ**، **آیکون‌های خیلی بزرگ**، **شبکه تصاویر** و **شبکه خیلی بزرگ**.
* **بزرگ‌نمایی پیوسته با `Ctrl + Scroll`:** تغییر اندازه روان از سطرهای فشرده جدول تا پیش‌نمایش‌های باکیفیت **۵۱۲ پیکسل** برای تصاویر، فایل‌های SVG و ویدیوها.
* **چیدمان خودکار و بهینه کارت‌ها:** حفظ تناسب دقیق کارت‌های پیش‌نمایش در هر اندازه صفحه‌نمایش و آزادسازی خودکار حافظه تصاویر هنگام بازگشت به نمای جدول.
* **درخت پوشه‌ها (Explorer) و پنل پیش‌نمایش:** مرور پوشه‌ها در کنار نتایج جستجو و مشاهده پیش‌نمایش تصاویر، ویدیوها، SVG و مشخصات کامل فایل.

### یکپارچگی با ویندوز ۱۱ و مصرف ثابت رم در سیستم‌تری
* **منوی راست‌کلیک بومی ویندوز ۱۱:** افزودن گزینه **Search+** به منوی راست‌کلیک فایل اکسپلورر، همراه با انتخاب چندتایی (`Ctrl` / `Shift`)، تغییر نام سریع با `F2`، برچسب‌های وضعیت کلیپ‌بورد (`COPIED` / `CUT`) و کشیدن و رها کردن (Drag & Drop) به سایر برنامه‌ها.
* **بازگردانی فوری و بدون صفحه خالی از سیستم‌تری (`DWMWA_CLOAK`):** باز کردن برنامه از سیستم‌تری، میانبر دسکتاپ یا نوار وظیفه پین‌شده تنها پس از رسم کامل رابط کاربری، بدون نمایش صفحه خاکستری خالی.
* **مصرف ثابت رم در سیستم‌تری و بدون فرسایش SSD:** ذخیره‌سازی جریانی کش در قطعات ۶۴ کیلوبایتی بدون اختصاص بافرهای بزرگ موقت در حافظه، با حفظ مصرف ثابت **حدود ۳۰ تا ۷۵ مگابایت رم و ۰٪ مصرف پردازنده** در حالت سیستم‌تری.

### رابط کاربری مدرن Fluent Glass و پشتیبانی کامل از فارسی
* **۵ سبک ظاهری متنوع:** انتخاب بین حالت‌های **مشکی (Black)**، **تیره (Dark)**، **خاکستری (Gray)**، **روشن (Light)** و **شیشه‌ای (Glass)** با شفافیت DWM ویندوز و قابلیت تنظیم رنگ و میزان شفافیت.
* **رنگ‌های اختصاصی، فونت و مقیاس DPI:** انتخاب از میان تم‌های رنگی آماده یا رنگ دلخواه RGB، تغییر مقیاس رابط کاربری (`۵۰٪` تا `۲۰۰٪` یا `Ctrl + / -`) و انتخاب هر فونت نصب‌شده در ویندوز.
* **پشتیبانی کامل دو زبانه و راست‌به‌چپ (RTL):** بومی‌سازی کامل **انگلیسی** و **فارسی** همراه با قرینه‌سازی خودکار چیدمان راست‌به‌چپ، انیمیشن‌های روان نوار ابزار و پنجره دوزبانه **حمایت مالی / Donate**.

---

## نصب برنامه

1. وارد صفحه [**Releases (انتشارها)**](https://github.com/3RUC3L33/Search_Plus/releases/) شوید.
2. آخرین نسخه فایل نصبی **`Search+_Setup.exe`** را دانلود کنید.
3. فایل نصبی را اجرا کرده و **+Search** را باز کنید.

*(نکته: برای استفاده از سرعت مستقیم NTFS MFT و پایش لحظه‌ای USN Journal، برنامه را با دسترسی Administrator اجرا کنید.)*

---

## میانبرهای صفحه‌کلید و ماوس

| میانبر | عملکرد |
| :--- | :--- |
| `Ctrl + Scroll` | بزرگ‌نمایی پیوسته بین نمای جدول و پیش‌نمایش‌های `512 px` |
| `Middle-Click + Drag` | جابه‌جایی روان (Pan) در جدول نتایج یا نمای شبکه‌ای تصاویر |
| `Ctrl + Numpad +` / `-` | افزایش یا کاهش مقیاس (DPI) رابط کاربری |
| `Ctrl + S` / `Ctrl + ,` | باز یا بسته کردن پنل تنظیمات |
| `F2` | تغییر نام مستقیم فایل یا پوشه انتخاب‌شده (در نمای جدول و شبکه) |
| `Ctrl + C` / `Ctrl + X` | کپی یا برش موارد انتخاب‌شده همراه با نمایش برچسب `COPIED` / `CUT` |
| `Delete` | انتقال موارد انتخاب‌شده به سطل زباله (`Shift + Delete` برای حذف دائمی) |
| `Double-Click` / `Enter` | باز کردن فایل یا پوشه انتخاب‌شده |
| `Right-Click` | باز کردن منوی راست‌کلیک بومی ویندوز |
| `Ctrl + Click` / `Shift + Click` | انتخاب هم‌زمان چند فایل و پوشه |

---

## نیازمندی‌های سیستم
* **سیستم‌عامل:** ویندوز ۱۰ (نسخه ۱۹۰۳ به بالا) یا ویندوز ۱۱ (64 بیتی)
* **دسترسی‌ها:** قابل اجرا با کاربر عادی؛ دسترسی Administrator برای ایندکس‌سازی مستقیم NTFS MFT پیشنهاد می‌شود

---
