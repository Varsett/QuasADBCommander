# Quas ADB Commander — User Guide

**Version:** 1.14.5 · **Platform:** Windows 10/11 x64 · **License:** MIT

[Русское руководство](USER_GUIDE.ru.md) · [README](README.md) · [Releases](https://github.com/Varsett/QuasADBCommander/releases)

Quas ADB Commander is a portable dual-panel file manager for Windows and Android devices connected over ADB. It combines file browsing, fast transfers, archive management, an application manager, a text editor, device tools and transfer verification in one window.

---

## 1. Installation and first launch

1. Download `QuasADBCommander-1.14.5-win64.zip` from the [Releases](https://github.com/Varsett/QuasADBCommander/releases) page.
2. Extract the archive to a folder where you have write access. Keep the structure:
   - `QuasADBCommander.exe`
   - `_internal/`
   - `Tools/` (contains `adb.exe`, `aapt2.exe`, `7z.exe` and related files)
3. Run `QuasADBCommander.exe`. No installer or administrator rights are required.

The application is portable. Its settings are stored in `settings.json` **next to the executable**. If an older copy exists in `%APPDATA%\QuasADBCommander\settings.json`, it is migrated automatically on the first launch. Delete `settings.json` to reset all settings.

![Main window](docs/main-en.png)

The main window has two panels: **PC** on the left and **Android** on the right. The active panel is highlighted with an accent-coloured border. The top bar contains workspace tabs, the middle area contains the file lists, and the bottom area contains the status/progress row, the log and the command buttons.

---

## 2. Connecting an Android device

### USB

1. On the device, open **Settings → About** and tap the build number several times to enable **Developer options**.
2. Enable **USB debugging**.
3. Connect the device by USB and confirm the debugging prompt on the device.
4. Quas ADB Commander detects the device automatically. The status row shows:

   `Connected: Model — Name — Serial number`

### Wi-Fi (ADB over TCP)

1. Connect the device and the PC to the same network.
2. On Android 11+ enable **Wireless debugging** in Developer options; for older devices, connect by USB first and run `adb tcpip 5555` (or use the device's existing wireless ADB port).
3. Click the device icon in the status row.
4. The **Wireless ADB (host:port)** field is prefilled with the device's detected IP address and port. Adjust the port if the device shows a different one.
5. Click **Connect**. The device appears in the device list and can be selected.

### Multiple devices

When more than one device is connected, a drop-down list appears next to `Connected:`. It shows the model, name and serial number of each device. Select the desired device in the list; the Android panel switches to it immediately. If only one device is connected, the list is hidden and full information is shown in the status row.

### Device dialog

The device icon opens the device dialog, which provides:

- the list of currently connected devices;
- wireless ADB **Connect** and **Disconnect** buttons;
- **Refresh** to re-scan devices;
- **Device information** — model, manufacturer, Android version, API level, serial number, CPU ABI, screen resolution, battery level/status and free/total storage.

The **Device and wireless ADB** item is also available in the file context menu.

---

## 3. Navigation and the file panels

- `Tab` switches the active panel. Clicking a panel also makes it active.
- `Enter` or double-click opens the selected folder, archive, file or application.
- `Backspace` goes to the parent folder.
- `Space` marks/unmarks the current item; `*` marks/unmarks all; `Ctrl+A` selects all.
- `Esc` clears marks.
- The path bar is editable: click it, type a path and press `Enter`. `Esc` restores the previous text, `Tab` returns focus to the file list. For the PC panel, enter `DRIVES` to show the drive list.
- `Alt+←` and `Alt+→` navigate backward and forward through the folder history.
- `Ctrl+D` adds the folder under the cursor to bookmarks; `Ctrl+B` opens the bookmarks list. The same commands are available in the context menu. If the cursor is on a file, the current folder is bookmarked.
- Use the **★** button next to the device icon to open bookmarks.
- The top tab bar stores independent PC/Android path pairs. Click **+** to create a workspace tab. Close extra tabs with the tab close button.

Sorting is available by clicking the **Name**, **Size** or **Date** headers.

---

## 4. Copying, moving and progress

1. Select or mark one or more items in the active panel.
2. Press `F5` to copy or `F6` to move them to the current folder of the other panel. A confirmation dialog lists the items.
3. You can also drag items between panels, or drag files/folders from Windows Explorer onto a panel. Hold `Shift` while dropping to move instead of copy.
4. `Ctrl+C`, `Ctrl+X`, `Ctrl+V` use the internal clipboard for copy, cut and paste.
5. `F2` renames the current item; `F7` creates a folder; `F8` or `Delete` removes selected items.

While copying, moving, packing or extracting, the status row shows a progress bar, percentage and estimated time:

`42% · ETA 00:01`

The progress covers local PC-to-PC copies, PC ↔ Android transfers, Android-to-Android copies, archive packing and archive extraction. For extraction to Android the progress is split into the extraction phase (0–50%) and the push phase (50–100%).

When **Verify checksums after copy** is enabled in settings (on by default), files are checked with SHA-256 or MD5 after transfer and the result is written to the log. Directories are checked only item-by-item for files inside them. For moves, a checksum mismatch prevents deletion of the source file.

The **STOP** button cancels the current operation; ADB and 7z subprocesses are terminated.

---

## 5. Device tools

### Screenshot

Right-click a file or empty area of the Android panel and choose **Screenshot from device**. Choose where to save the PNG on the PC. The screenshot is taken with `adb exec-out screencap -p` and saved directly to the selected path.

### APK information

Right-click an `.apk`, `.xapk` or `.apks` file on PC, or an APK on Android, and choose **APK information**. For an installed application in the Application manager the base APK is pulled temporarily. The dialog shows:

- application label and package name;
- version name/code;
- minimum and target SDK;
- requested permissions;
- the application icon (extracted from the APK; adaptive icons are resolved to a raster fallback).

APK metadata requires `aapt2.exe` in `Tools/`.

### File properties and permissions

`Alt+Enter` or **Properties** in the context menu shows name, path, type, size and modification date. For files on Android the dialog also contains an editable octal permissions field (for example `644` or `755`). Pressing **OK** applies `chmod` on the device.

### Device information

Open the device icon dialog and press **Device information**. It shows model, manufacturer, Android release, API level, serial number, CPU ABI, display resolution, battery and storage usage.

---

## 6. Archives

- Open a `.7z`, `.zip`, `.rar`, `.gz`, `.tar`, `.bz2`, `.xz`, `.cab`, `.iso`, `.tgz`, `.tbz2`, `.lz`, `.lzma`, `.zst` or a first part of a multipart archive (`.7z.001`, `.7z.1`, etc.) with `Enter` or double-click.
- Inside an archive, folders behave like normal folders. `F4` extracts the selected file to a temporary folder and opens it in the built-in editor; saving updates the file inside the archive.
- `F5` on marked archive items extracts them; the extraction dialog lets you choose a PC folder or the current Android folder.
- **Unpack** in the context menu extracts the current/marked items. **Pack** packs marked items of the PC panel into a new `.7z` archive.
- Supported formats: 7z, ZIP, RAR, GZ, TAR, BZ2, XZ, CAB, ISO and multipart archives.

![Archive browser](docs/archive-en.png)

---

## 7. Application manager

Open the category drop-down at the right side of the status row and choose one of:

- **All** — installed packages
- **System** — system packages
- **Third-Party** — user-installed packages
- **Enabled** / **Disabled**
- **Filtered** — packages matching the text filter
- **Removed** — packages removed for the current user
- **Update System** — preinstalled application updates
- **Select Apps** — return to the Android file browser

On opening a category, the list shows **package names only**. Application names are not read automatically. Press the **A** button to load and show application names; press **A** again to return to package names. The **R** button resets the category/filter/name display and returns to the file browser.

`Ctrl+F3` opens the filter dialog. Enter comma-separated phrases and choose **All** (all phrases must match) or **Any** (at least one must match). The filter is applied to the current package list.

![Application manager](docs/apps-en.png)

The application context menu provides:

- Uninstall application
- Soft uninstall (keep data)
- Clear cache and data
- Disable / Enable
- Launch application
- Soft stop / Force stop / Restart
- View application status
- View running applications
- APK information
- Screenshot from device
- **Selected app list to file** — save the selected package names to a text file
- Extract APK/OBB
- View full path
- Restore (in **Removed** category)
- Remove Update (in **Update System** category)

`Space` marks an application; `Ctrl+A` selects all applications in the list. The context menu deliberately does not contain bookmarks or device-management items.

---

## 8. Built-in text editor

`F4` opens the selected text file in the built-in editor. The editor is non-modal, so you can keep several files open.

![Built-in editor](docs/editor-en.png)

Toolbar controls:

- **Font** — choose among installed code-friendly fonts (Cascadia Code/Mono, JetBrains Mono, Fira Code, Source Code Pro, Consolas, Lucida Console, DejaVu Sans Mono, Roboto Mono, IBM Plex Mono, Courier New, plus the UI font). The selection is remembered.
- **A− / A+** — decrease or increase the editor font size. The current size is shown between the buttons.
- **Encoding** — UTF-8, UTF-8-SIG, cp1251, cp866, cp1252, UTF-16 variants and Latin-1. Changing the encoding reloads the file and asks for confirmation if there are unsaved changes.
- **WRAP** — toggle word wrap.
- **Ctrl+S** — save the file. For Android files the file is pushed back to the device; for archive entries the archive is updated.
- **F11** — toggle full-screen editing. `Esc` leaves full screen first; pressing `Esc` again closes the window (with a save prompt if modified).

Keyboard shortcuts:

| Key | Action |
|---|---|
| `Ctrl+S` / `F2` | Save |
| `F3` / `Ctrl+F` | Find; `Enter` in the find bar jumps to the next match |
| `Ctrl+=` / `Ctrl+-` / `Ctrl+0` | Increase / decrease / reset font size |
| `F11` | Full screen |
| `Esc` | Leave full screen or close |

Syntax highlighting is available for PowerShell, batch/cmd, shell, SQL, Python, JavaScript/TypeScript, JSON, ini/cfg/conf and log files. The brightness of keywords, strings, numbers, comments and operators was increased in 1.14.x.

---

## 9. Search

`F3` asks for a filename pattern (`*` and `?` wildcards are supported) and searches the current folder tree:

- on PC — recursively from the current local folder;
- on Android — with `find` on the device.

Results appear in a separate window; double-clicking a result navigates to the containing folder and selects the item.

---

## 10. Settings (F12)

Press `F12` or click the gear button next to `?` to open settings.

![Settings](docs/settings-en.png)

- **Log** — one combined section with **Output** (Off / Window / File / Both) and **Log level** (Error / Important / Detailed / Debug).
- **Appearance** — accent colour (Blue, Green, Purple, Amber, Red, Teal) and row density (Compact / Normal / Comfortable).
- **Copy verification** — enable/disable checksum verification and choose SHA-256 or MD5.
- **System** — **Desktop shortcut** toggle. When switched on, a shortcut to the executable is created on the desktop; when switched off, it is removed.

The log output can also be accessed with the right-click menu: copy line, select all, copy all, clear log, scroll to bottom. Log messages use normal sentence case; only acronyms and proper names remain uppercase.

---

## 11. Help

`F1` or the `?` button opens the built-in help with navigation keys, file operations, editor shortcuts, archive operations, application manager operations, tool setup and the file colour legend.

![Help window](docs/help-en.png)

---

## 12. Hotkeys summary

| Key | Action |
|---|---|
| `Tab` | Switch active panel |
| `Enter` / double-click | Open |
| `Backspace` | Parent folder |
| `Space` | Mark/unmark |
| `*` | Mark/unmark all |
| `Ctrl+A` | Select all |
| `Ctrl+C` / `Ctrl+X` / `Ctrl+V` | Clipboard copy / cut / paste |
| `Alt+←` / `Alt+→` | History back / forward |
| `Ctrl+D` / `Ctrl+B` | Add bookmark / open bookmarks |
| `Alt+Enter` | Properties |
| `F1` | Help |
| `F2` | Rename |
| `F3` | Search |
| `F4` | Built-in editor |
| `F5` | Copy to the other panel |
| `F6` | Move to the other panel |
| `F7` | New folder |
| `F8` / `Del` | Delete / uninstall application |
| `F9` / `F10` | Android/data / Android/obb |
| `F11` | Full screen in the editor |
| `F12` | Settings |
| `Alt+X` | Exit |
| `Ctrl+F3` | Application filter |

---

## 13. Troubleshooting

**`adb.exe` is not found.** Keep `adb.exe`, its DLLs, `aapt2.exe`, `7z.exe` and `aapt-arm-pie2` in the `Tools` folder next to the executable. You can also start the app with `-ToolsPath "C:\path\to\Tools"`.

**Device is shown as disconnected.** Check the USB cable, enable USB debugging, and confirm the RSA fingerprint prompt on the device. Reconnect the cable or restart the ADB server (`adb kill-server`, then `adb start-server`).

**Wi-Fi connection fails.** Make sure the device and PC are on the same network, wireless debugging is enabled, and the `host:port` matches the port shown on the device. Use the **Refresh** button in the device dialog after enabling wireless debugging.

**Application names are not shown.** This is intentional: opening a category shows package names only. Press **A** to read and display application names; the first read may ask for confirmation and can take some time for large lists.

**A transfer is slow or shows 0% for a long time.** Large folders are pushed/pulled recursively and progress is updated by polling the destination; the bar can stay at 0% until the first data reaches the destination. Press **STOP** to cancel.

**Settings are not saved.** The application writes `settings.json` next to the executable. Make sure the folder is writable (avoid read-only folders such as `C:\Program Files` unless you have write permissions).

**Archive operations fail.** Verify that `7z.exe` and `7z.dll` are present in `Tools/`. For APK metadata and icon extraction, `aapt2.exe` is required.

---

## 14. License

Quas ADB Commander is distributed under the MIT License. See [LICENSE](LICENSE).
