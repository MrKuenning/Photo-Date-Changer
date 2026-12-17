<p align="center">
  🚀 <strong><a href="https://mrkuenning.github.io">Explore more apps &amp; tools in the MrKuenning App Portfolio →</a></strong>
</p>

# Photo Date Changer

<p align="center">
  <img src="assets/icon.png" alt="Photo Date Changer Logo" width="128" />
</p>

<p align="center">
  A clean, fast desktop app for adding or fixing dates on old scanned photos—individually or in batches—even when you only know the decade, year, or month.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.3-blue?style=flat" alt="Version" />
  <img src="https://img.shields.io/badge/Python-3.10%2B-blue?style=flat" alt="Python" />
  <img src="https://img.shields.io/badge/UI-PyQt6-green?style=flat" alt="PyQt6" />
  <img src="https://img.shields.io/badge/Metadata-pyexiv2-orange?style=flat" alt="pyexiv2" />
  <img src="https://img.shields.io/badge/platform-Windows%20%7C%20Linux%20%7C%20macOS-lightgrey?style=flat" alt="Platform" />
</p>

---

## Main Screenshot

<p align="center">
  <img width="1184" height="774" alt="photo-date-changer-screenshot" src="https://github.com/user-attachments/assets/b2e8cc54-3442-4d84-a912-d7c48a1a6e78" />
</p>

---

## Key Features

- **Pick Dates in Seconds, Even Approximate Ones:** Choose just a **decade** (like the 1970s), a **year**, a **month**, or an **exact day**—ideal for scanned family photos where you don't know the exact date.
- **See Existing Dates at a Glance:** Photos with a date already saved show it in the list and highlight their matching decade, year, and month buttons with an amber outline.
- **Date One Photo or a Whole Batch:** Click through photos one by one with **Apply & Next**, or select multiple photos (or all undated photos) to date an entire album at once.
- **Drag, Drop, Search & Sort:** Drop photos or entire folders right onto the window, filter by filename or year, show only undated photos, or sort by name and date.
- **Safe & Reversible:** Updates photo dates without degrading image quality, includes an **Undo** button for date changes, and asks for confirmation before deleting any photo.
- **Light & Dark Mode:** Switch between Light and Dark themes anytime from the top toolbar.

<!-- TODO: Add screenshot of Key Features (e.g., Quick Date Picker with amber current-date outlines and Dark Mode) -->

---

## Quick Start

### Prebuilt Release (Windows — No Python Required)

1. Download the latest `PhotoDateChanger-v1.3.exe` from the [Releases](https://github.com/MrKuenning/Photo-Date-Changer/releases) page (or find your compiled build in `releases/`).
2. Double-click **`PhotoDateChanger-v1.3.exe`** to launch the app.

<details>
<summary>Install and Run from Source (Windows, macOS, Linux)</summary>

**Requirements:** Python **3.10+** (no GPU required).

#### Windows

1. Clone or download this repository.
2. Double-click **`Install - Photo Date Changer (Windows).bat`** to create an isolated `.venv` virtual environment and install dependencies.
3. Double-click **`Run - Photo Date Changer (Windows).bat`** to launch the app.

#### macOS & Linux

1. Clone or download this repository and open a terminal in the project folder.
2. Make the installer and launcher scripts executable:
   ```bash
   chmod +x "Install - Photo Date Changer (macOS-Linux).sh" "Run - Photo Date Changer (macOS-Linux).sh"
   ```
3. Run the installer to create `.venv` and install dependencies:
   ```bash
   ./"Install - Photo Date Changer (macOS-Linux).sh"
   ```
4. Launch the app:
   ```bash
   ./"Run - Photo Date Changer (macOS-Linux).sh"
   ```

#### Building the Standalone Windows `.exe`

Double-click **`releases\Compile EXE.bat`** (or run it from a terminal). It reads `__version__` from `app/__init__.py` and outputs a versioned standalone executable to `releases\PhotoDateChanger-v1.3.exe`.

</details>

---

## Usage Guide

### 1. Load Your Photos
- Drag and drop individual photos or entire folders anywhere onto the window, or click **+ Add Photos** / **Open Folder**.
- By default, **Replace list when dropping files** is checked so dropping a new batch starts a fresh list. Uncheck it if you want to append more photos instead.

### 2. Find & Filter Photos
- Use the search box (**Filter by name or year...**) to narrow the list by filename or year (for example, `1950`).
- Use the **Sort** dropdown to order by **Name (A–Z / Z–A)** or **Date (Oldest / Newest)**.
- Toggle **No Date Only** to focus strictly on photos that still need a date.
- When you update a photo's date, active filters automatically re-apply so completed photos move out of your filtered view.

<!-- TODO: Add screenshot of Filtering, Sorting, and Batch Selection -->

### 3. Pick a Date
- **1. Decade:** Click a decade (`1910s`–`2020s`) to jump straight to that era.
- **2. Year:** Click one of the 10 years shown, or type any year (`1800`–`2099`) into the spinbox.
- **3. Month (optional):** Click a month (`Jan`–`Dec`), or leave it unselected to default to January 1st.
- **4. Day (optional):** Pick a specific day (`1`–`31`), or leave it as `Unknown (1st)`.
- If the currently selected photo already has a date within `1910`–`2029`, its matching **Decade**, **Year**, and **Month** buttons are outlined in amber.

### 4. Apply, Batch Date, Undo, or Delete
- **Single Photo:** Click **Apply & Next →** (`Ctrl+Enter`) to save the date and automatically advance to the next photo.
- **Batch Dating:** Select multiple photos (`Ctrl+Click`, `Shift+Click`, **All**, or **Undated**) and click **Apply to Selected** (`Ctrl+S`).
- **Recent Dates:** Click any chip under **Recent dates** to reuse a date you just applied.
- **Undo / Delete:** Press `Ctrl+Z` (or click **Undo**) to revert the last date change, or click **Delete** (`Delete` key) and confirm to remove unwanted photos from disk.

<!-- TODO: Add screenshot of Dark Mode -->

### Keyboard Shortcuts

| Shortcut | Action |
|---|---|
| `Ctrl+Enter` | Apply date and advance to next photo |
| `Ctrl+S` | Apply date to selected photo(s) |
| `Ctrl+Z` | Undo last date change |
| `Ctrl+A` | Select all visible photos |
| `Delete` | Delete selected photo(s) from disk (when photo list is focused) |

---

## All Features

<details>
<summary>Click to expand full technical feature list</summary>

- **Language & UI Framework:** Python 3.10+ with PyQt6 (`Fusion` style) and responsive `QSplitter` 3-pane layout with pinned action buttons and persistent Light/Dark theme QSS styling.
- **Lossless EXIF Metadata Engine (`pyexiv2` + Pillow fallback):**
  - Reads and writes `Exif.Photo.DateTimeOriginal`, `Exif.Photo.DateTimeDigitized`, and `Exif.Image.DateTime` in `YYYY:MM:DD HH:MM:SS` format (defaulting time to `12:00:00` noon to prevent timezone day-shift issues).
  - Modifies EXIF metadata in-place without re-encoding JPEG/image pixel data.
  - Configures `pyexiv2.set_log_level(4)` to prevent non-fatal MakerNote warnings (such as Sony DSC-V1 `Sony1` directory entries) from aborting EXIF reads/writes, with a Pillow `Image.getexif()` fallback reader.
- **Windows Pre-1970 Filesystem Timestamps (`ctypes` / `SetFileTime`):**
  - Updates file Creation and Modification timestamps via Win32 `kernel32.CreateFileW` / `SetFileTime` using `FILETIME` (1601 epoch), supporting historical dates prior to 1970 (1800–2099) that standard POSIX `os.utime` rejects on Windows.
  - Falls back to `os.utime` on macOS/Linux for dates `>= 1970`.
  - Preserves original file timestamps when **Also update file Created & Modified dates** is unchecked.
- **Supported Image Formats:**
  - Read/Preview & Filesystem Timestamps: `.jpg`, `.jpeg`, `.png`, `.tif`, `.tiff`, `.webp`, `.bmp` (with EXIF auto-orientation via `QImageReader.setAutoTransform(True)`).
  - EXIF Date Writing: `.jpg`, `.jpeg`, `.png`, `.tif`, `.tiff`, `.webp`.
- **In-Memory Caching & Undo:**
  - Caches decoded `48×48` thumbnails (`_thumb_cache`) and `PhotoMetadata` snapshots (`_metadata_cache`) for fast live filtering/sorting.
  - Stores full `PhotoMetadata` snapshots per apply operation in `_undo_stack`, restoring both EXIF tags (removing tags via `None` if none existed originally) and original file timestamps.
- **Packaging:** PyInstaller `--onefile --windowed` build (`releases/Compile EXE.bat`) bundling `pyexiv2` native libraries and `assets/app_icon.ico`.

</details>

---

## Additional Info

- **Configuration / Data Files:**
  - Theme preference (`dark_mode`) is stored via Qt `QSettings("PhotoDateChanger", "PhotoDateChanger")` (Windows Registry `HKEY_CURRENT_USER\Software\PhotoDateChanger\PhotoDateChanger`, macOS `.plist`, or Linux `~/.config/PhotoDateChanger/PhotoDateChanger.conf`).
  - No external config files, databases, or log files are written to the project folder.

<details>
<summary>Project Structure</summary>

```text
.
├── app/                                      # Application source code
│   ├── __init__.py                           # Package version (__version__ = "1.3")
│   ├── main.py                               # Application entry point
│   ├── metadata.py                           # EXIF (pyexiv2/Pillow) & Win32 SetFileTime metadata engine
│   └── ui_main.py                            # PyQt6 main window, date picker, filters & theme styling
├── assets/                                   # Icons and static assets
│   ├── app_icon.ico                          # Multi-resolution Windows icon
│   └── icon.png                              # 256x256 PNG app logo
├── releases/                                 # Compiled executables & build script
│   └── Compile EXE.bat                       # PyInstaller build script -> releases/PhotoDateChanger-v<version>.exe
├── Install - Photo Date Changer (Windows).bat
├── Install - Photo Date Changer (macOS-Linux).sh
├── Run - Photo Date Changer (Windows).bat
├── Run - Photo Date Changer (macOS-Linux).sh
├── requirements.txt
├── README.md
└── CHANGELOG.md
```

</details>
