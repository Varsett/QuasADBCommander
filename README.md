# Quas ADB Commander

![Quas ADB Commander main window](docs/main-en.png)

**Quas ADB Commander** is a portable dual-panel file manager for Windows that connects your PC with Android devices — Meta Quest headsets, phones and tablets — over ADB. Copy and move files between PC and Android, manage APK/XAPK/APKS packages and installed applications, browse and create archives, edit text files with syntax highlighting, inspect connected devices, take screenshots and verify transfers — all in one dark-themed window.

**Version:** 1.14.5 · **Platform:** Windows 10/11 x64 · **License:** MIT

**Languages:** English (this file) · [Русский](README.ru.md)

**Documentation:** [User Guide](USER_GUIDE.md) · [Руководство пользователя](USER_GUIDE.ru.md)

## Download

Get the latest build from the [Releases](https://github.com/Varsett/QuasADBCommander/releases/latest) page.

Release asset: `QuasADBCommander-1.14.5-win64.zip`

Starting with 1.14.5 the distribution is slim: unused Qt modules (QML/Quick/OpenGL/PDF/Network/SVG/VirtualKeyboard) and extra translation catalogs are excluded, reducing `_internal` from ~113 MB to ~61 MB.

1. Download and extract the archive to any folder.
2. Keep `QuasADBCommander.exe`, `_internal/` and `Tools/` together.
3. Run `QuasADBCommander.exe`.

No installer is required. The application is portable: `settings.json` is created next to the executable and stays there. On first launch, settings from the older `%APPDATA%\QuasADBCommander` location are migrated automatically.

## Features

- **Dual-panel file manager** — PC and Android panels with sorting by name, size or date; quick navigation, marks, path bars and manual path entry (`DRIVES` is supported for PC).
- **Fast transfers** — copy (`F5`) and true cross-panel move (`F6`) between PC and Android, PC → PC and Android → Android. Drag and drop files between panels or from Explorer; hold `Shift` to move.
- **Progress and ETA** — a progress bar, percentage and estimated time are shown in the status bar for copy, move, archive extraction and packing.
- **Integrity checks** — optional SHA-256 or MD5 verification after copying files.
- **Device status and switching** — the status bar shows the connected device as `Model — Name — Serial`. When several devices are connected, a drop-down list lets you switch between them. The device dialog supports USB/Wi-Fi devices, wireless ADB (`host:port`, with automatic IP detection) and device information.
- **Device tools** — device information (model, manufacturer, Android version, API level, CPU, display, battery, storage), screenshots saved straight to the PC panel folder, and APK details (package, version, SDK levels, permissions, icon via `aapt2`).
- **Bookmarks and history** — add a bookmark for the folder under the cursor (`Ctrl+D`), open bookmarks (`Ctrl+B`) and navigate back/forward through folder history (`Alt+←` / `Alt+→`).
- **Workspace tabs** — keep several PC/Android path pairs in tabs.
- **Archives** — browse 7z, ZIP, RAR, GZ, TAR, BZ2, XZ, CAB, ISO and multipart archives as folders; extract selected items to PC or Android; pack marked items into `.7z`; edit extracted files in the built-in editor.
- **Application manager** — categories (All, System, Third-Party, Enabled, Disabled, Filtered, Removed, Update System), text filter (`Ctrl+F3`), package-name view by default and application names loaded only when you press **A**. Uninstall, disable/enable, clear data, launch, stop, restart, view status, extract APK/OBB, save the selected app list to a file and more.
- **Built-in editor** — UTF-8, UTF-8-SIG, cp1251, cp866, cp1252, UTF-16 and Latin-1 encodings, word wrap, search, brightness-tuned syntax highlighting, code-friendly font selection, font size controls and full-screen mode.
- **Properties and permissions** — view file size, dates and permissions; on Android, change octal `chmod` permissions.
- **Settings (F12)** — combined log output/level section, accent colour, row density, checksum verification and a desktop shortcut toggle.
- **Portable** — no installer; `settings.json` lives next to the executable and can be copied together with the application folder.

## Quick start

1. On the Android device, enable **Developer options → USB debugging** and connect it by USB (or connect over Wi-Fi with ADB).
2. Run `QuasADBCommander.exe`. The first available device is selected automatically.
3. Use the **PC** and **Android** panels to browse files. `Tab` switches the active panel, `Enter` opens a folder or file, `Backspace` goes up.
4. Press `F5` to copy selected/marked items to the other panel, or `F6` to move them.
5. For a device over Wi-Fi, click the device icon in the status row, enter `host:port` (the current IP is detected automatically) and press **Connect**.
6. Press `F12` to adjust logging, accent colour, row density, checksum verification and the desktop shortcut.

## Hotkeys

| Key | Action |
|---|---|
| `Tab` | Switch active panel |
| `Enter` / double click | Open folder / archive / file |
| `Backspace` | Go to parent folder |
| `Space` | Mark / unmark item |
| `*` | Mark / unmark all |
| `Ctrl+A` | Select all |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Copy / cut / paste (internal clipboard) |
| `Alt+←` / `Alt+→` | Folder history back / forward |
| `Ctrl+D` / `Ctrl+B` | Add bookmark / open bookmarks |
| `Alt+Enter` | Properties |
| `F1` | Help |
| `F2` | Rename |
| `F3` | Search |
| `F4` | Edit in built-in editor |
| `F5` | Copy to the other panel |
| `F6` | Move to the other panel |
| `F7` | New folder |
| `F8` / `Del` | Delete (uninstall in Application manager) |
| `F9` / `F10` | Go to `Android/data` / `Android/obb` |
| `F11` | Full screen in the editor |
| `F12` | Settings |
| `Alt+X` | Exit |
| `Ctrl+F3` | Application filter (in Application manager) |

In the editor: `Ctrl+S` / `F2` — save, `F3` / `Ctrl+F` — find, `Ctrl+=` / `Ctrl+-` / `Ctrl+0` — increase / decrease / reset font size, `F11` — full screen, `Esc` — leave full screen or close.

## Requirements

- Windows 10 or Windows 11 (x64)
- An Android device with USB debugging enabled
- For APK analysis and label extraction: `aapt2.exe` and/or `aapt-arm-pie2` (included in `Tools/`)
- For archive operations: `7z.exe` (included in `Tools/`)

## License

This project is released under the [MIT License](LICENSE).

---

[Русская версия README](README.ru.md) · [User Guide](USER_GUIDE.md) · [Releases](https://github.com/Varsett/QuasADBCommander/releases)
