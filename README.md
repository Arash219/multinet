# MultiNet for Windows

MultiNet helps you manage multiple internet connections, lock Windows traffic to a primary network with optional backup failover, and diagnose Wi-Fi, Bluetooth and USB receiver issues.

**Latest stable release** · **MultiNet 0.1.3** — [Download from Releases](https://github.com/Arash219/multinet/releases/latest)

## Quick Start

### Windows Installer (Recommended)
1. Download `MultiNet-Setup.exe` and `SHA256.txt` from the [Releases page](https://github.com/Arash219/multinet/releases/latest).
2. Verify checksum in PowerShell: `Get-FileHash .\MultiNet-Setup.exe -Algorithm SHA256`.
3. Run `MultiNet-Setup.exe` to install MultiNet with Desktop, Start Menu, and optional Startup shortcuts. User data is stored safely in `%LOCALAPPDATA%\MultiNet\data`.

### Windows Portable
1. Download `MultiNet-Portable.zip` and `SHA256.txt` from the [Releases page](https://github.com/Arash219/multinet/releases/latest).
2. Verify checksum in PowerShell: `Get-FileHash .\MultiNet-Portable.zip -Algorithm SHA256`.
3. Exit any running instance from the system tray and extract the entire ZIP into a writable folder.
4. Run `MultiNet.exe`. Use `Create-Desktop-Shortcut.bat` to create Desktop and Start Menu shortcuts.

## What's New in 0.1.3

- **Freeze-Resistant Self-Updater & Verified Restart:** Fixes getting stuck on "Restarting…" by using the absolute PowerShell path with spawn error handling, forcing keep-alive socket close on shutdown, writing `data\update.log` unconditionally, retrying locked files for 6 seconds (Defender scans), updating `browser-extension/` in-place when Chrome is open, verifying `/api/health` after relaunch with automatic fallback to signed `runtime\node.exe`, relaunching after rollbacks, and showing clear timeout guidance after 90 seconds.
- Includes everything from `0.1.2`: Windows Installer (`MultiNet-Setup.exe`), dual storage (`%LOCALAPPDATA%\MultiNet\data`), native C# launcher (`MultiNet.exe`), Network Lock `service v6`, System Health & Permissions tab (19 checks), redacted GitHub bug reports, and dismissible tray repair summaries.

> Note: Executables are not yet Authenticode-signed, so Windows SmartScreen may show a prompt on first launch. All release files are scanned cleanly with Windows Defender.

## راهنمای فارسی

آخرین نسخهٔ پایدار: **MultiNet 0.1.3** — [دریافت از صفحهٔ انتشار](https://github.com/Arash219/multinet/releases/latest)

### نصب با نصاب ویندوز (پیشنهادی)
۱. فایل‌های `MultiNet-Setup.exe` و `SHA256.txt` را از صفحهٔ انتشار دانلود کنید.
۲. سلامت فایل را با `Get-FileHash .\MultiNet-Setup.exe -Algorithm SHA256` بررسی کنید.
۳. فایل `MultiNet-Setup.exe` را اجرا کنید. داده‌های کاربر در `%LOCALAPPDATA%\MultiNet\data` نگهداری می‌شوند و آپدیت‌های بعدی به‌صورت خودکار با فایل نصاب انجام می‌شوند.

### استفاده از نسخهٔ پرتابل
۱. فایل‌های `MultiNet-Portable.zip` و `SHA256.txt` را دانلود و با `Get-FileHash .\MultiNet-Portable.zip -Algorithm SHA256` بررسی کنید.
۲. نسخهٔ قبلی را از منوی کنار ساعت ببندید (اگر `0.1.1` در حال آپدیت گیر کرده یک بار دستی خارج شوید)، کل ZIP را در یک پوشهٔ قابل‌نوشتن استخراج کنید و `MultiNet.exe` را اجرا کنید.
۳. برای ساخت میان‌بر دسکتاپ و منوی شروع از `Create-Desktop-Shortcut.bat` استفاده کنید.

---

Created by [Arash Helaleh](https://github.com/Arash219) · MIT License