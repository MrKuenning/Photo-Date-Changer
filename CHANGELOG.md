# Changelog

All notable changes to **Photo Date Changer** will be documented in this file.

## [1.3] - 2026-12-12

### Added
- **Replace list when dropping files** checkbox (enabled by default).
- Sorting and filtering controls at the top of the photo list: search by filename or year, sort by Name (A–Z / Z–A) or Date (Oldest / Newest), and **No Date Only** filter toggle.
- Amber outline on Decade, Year, and Month buttons matching the currently selected photo's EXIF taken date (cleared when multiple differing dates are selected or when the year is outside `1910`–`2029`).
- **Delete** button (and `Delete` key shortcut) with a confirmation dialog to remove selected photo(s) from disk.

### Fixed
- Muted non-fatal `exiv2` MakerNote warnings (`pyexiv2.set_log_level(4)`) and added a Pillow EXIF fallback so cameras like Sony DSC-V1 read and write EXIF dates reliably.
- Re-applied active filters and sort order automatically after applying a date or undoing.
- Pinned **Apply & Next →** and **Apply to Selected** below the right-panel scroll area so action buttons never go off-screen.

## [1.1] - 2026-11-16

### Added
- Reorganized project into `app/`, `assets/`, and `releases/` directories (`app/__init__.py` with `__version__ = "0.2.0"`).
- Added Windows and macOS/Linux installer scripts (`Install - Photo Date Changer (Windows).bat` and `Install - Photo Date Changer (macOS-Linux).sh`) that create an isolated `.venv` and install dependencies from `requirements.txt`.
- Added Windows and macOS/Linux launcher scripts (`Run - Photo Date Changer (Windows).bat` and `Run - Photo Date Changer (macOS-Linux).sh`).
- Multi-resolution app icon (`assets/app_icon.ico`) used for both the application window and the compiled `.exe`.
- Light and Dark mode toolbar toggle with persistent `QSettings` preference.

### Changed
- Updated `releases/Compile EXE.bat` to build versioned executables (`releases/PhotoDateChanger-v<version>.exe`) using `.venv` when present and embedding `assets/app_icon.ico`.
- Updated `README.md` with cross-platform install/run instructions for Windows, macOS, and Linux.

## [0.1.0] - 2026-11-13

### Added
- Initial PyQt6 desktop application (`main.py`, `ui_main.py`, `metadata.py`).
- Drag-and-drop and file/folder picker for loading photos with EXIF auto-oriented thumbnails and preview.
- Quick progressive date picker supporting Decade (`1910s`–`2020s`), Year (`1800`–`2099`), optional Month, and optional Day.
- Batch dating support via multi-selection, **All**, and **Undated** quick-select buttons.
- **Apply & Next →** (`Ctrl+Enter`), **Apply to Selected** (`Ctrl+S`), **Recent dates** chips, and **Undo** (`Ctrl+Z`).
- Lossless EXIF date writing (`DateTimeOriginal`, `DateTimeDigitized`, `DateTime`) via `pyexiv2`.
- Windows file Created & Modified timestamp updates supporting pre-1970 dates via `SetFileTime`.
