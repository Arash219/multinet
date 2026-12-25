# MultiNet for Windows

MultiNet helps you manage multiple internet connections, lock Windows traffic to a primary network with optional backup failover, and diagnose Wi-Fi, Bluetooth and USB receiver issues.

**Latest stable release** · **MultiNet 0.1.2** — [Download from Releases](https://github.com/Arash219/multinet/releases/latest)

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

## What's New in 0.1.2

- **Windows Installer (`MultiNet-Setup.exe`) & Dual Storage:** First official x64 Inno Setup installer alongside the portable archive; installed mode stores data in `%LOCALAPPDATA%\MultiNet\data` and updates via `MultiNet-Setup.exe`.
- **Native C# Launcher (`MultiNet.exe`):** Launches core, tray, and dashboard directly with `asInvoker`, `PerMonitorV2` DPI awareness, and proper PE metadata — zero `wscript.exe` dependency.
- **Network Lock (`service v6`) & Adapter Stability:** Persistent GUID identity across `Disabled` states, `Enabling`/`Disabling` transition states, single-prompt UAC via the service, and Web Dashboard Wi-Fi enable/disable controls.
- **Peripherals, System Health & Redacted Bug Reports:** Priority PnP scan with `CIM` fallback, normalized `{}` `ContainerId` merging, 5-type classification (`bluetooth_le`, `unknown_usb` with one-click overrides), new **System Health & Permissions** tab (19 non-admin checks), and one-click **Copy Report** / **Report Bug on GitHub** buttons with automatic PII scrubbing.
- **Tray Repair Panel UX:** Explicit **Close** button on finished repair summaries plus automatic dismissal when closing the popup.

> Note: Executables are not yet Authenticode-signed, so Windows SmartScreen may show a prompt on first launch. All release files are scanned cleanly with Windows Defender.

## راهنمای فارسی

آخرین نسخهٔ پایدار: **MultiNet 0.1.2** — [دریافت از صفحهٔ انتشار](https://github.com/Arash219/multinet/releases/latest)

### نصب با نصاب ویندوز (پیشنهادی)
۱. فایل‌های `MultiNet-Setup.exe` و `SHA256.txt` را از صفحهٔ انتشار دانلود کنید.
۲. سلامت فایل را با `Get-FileHash .\MultiNet-Setup.exe -Algorithm SHA256` بررسی کنید.
۳. فایل `MultiNet-Setup.exe` را اجرا کنید. داده‌های کاربر در `%LOCALAPPDATA%\MultiNet\data` نگهداری می‌شوند و آپدیت‌های بعدی به‌صورت خودکار با فایل نصاب انجام می‌شوند.

### استفاده از نسخهٔ پرتابل
۱. فایل‌های `MultiNet-Portable.zip` و `SHA256.txt` را دانلود و با `Get-FileHash .\MultiNet-Portable.zip -Algorithm SHA256` بررسی کنید.
۲. نسخهٔ قبلی را از منوی کنار ساعت ببندید، کل ZIP را در یک پوشهٔ قابل‌نوشتن استخراج کنید و `MultiNet.exe` را اجرا کنید.
۳. برای ساخت میان‌بر دسکتاپ و منوی شروع از `Create-Desktop-Shortcut.bat` استفاده کنید.

---

Created by [Arash Helaleh](https://github.com/Arash219) · MIT License