# MultiNet for Windows

MultiNet helps you manage multiple internet connections, lock Windows traffic to a primary network with optional backup failover, and diagnose Wi-Fi, Bluetooth and USB receiver issues.

**Latest stable release** · **MultiNet 0.1.5** — [Download from Releases](https://github.com/Arash219/multinet/releases/latest)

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

## What's New in 0.1.5

- **Automatic Relaunch After Silent In-App Updates:** `MultiNet-Setup.exe` now automatically stops stale `MultiNet` / `MultiNet-Tray.ps1` processes during `ssInstall` and relaunches `MultiNet.exe --tray-only` as the original user (`runasoriginaluser`) after `/SILENT /RESTARTAPPLICATIONS` upgrades. `SelfUpdater` also uses `Start-Process -Verb RunAs` and only shuts down the running core after exit code `0`.
- **Fast Network Lock Unlock & Swap (`serviceRevision: 8`):** Batches all interface metric restorations into **one** PowerShell call inside `Unlock()` and `Prefer()`, calls `Publish()` immediately after clearing WFP filters, preempts in-flight `Probe()`/`Tick()` loops when a user command arrives, and tightens client (`25ms`) and tray (`100ms`) polling intervals.
- Includes everything from `0.1.4` and `0.1.3`: one-click Primary/Backup priority swap (`⇄`), freeze-resistant portable self-updater, dual storage (`%LOCALAPPDATA%\MultiNet\data`), native C# launcher (`MultiNet.exe`), System Health & Permissions tab (19 checks), redacted GitHub bug reports, and dismissible tray repair summaries.

> Note: Executables are not yet Authenticode-signed, so Windows SmartScreen may show a prompt on first launch. All release files are scanned cleanly with Windows Defender.

## راهنمای فارسی

آخرین نسخهٔ پایدار: **MultiNet 0.1.5** — [دریافت از صفحهٔ انتشار](https://github.com/Arash219/multinet/releases/latest)

### نصب با نصاب ویندوز (پیشنهادی)
۱. فایل‌های `MultiNet-Setup.exe` و `SHA256.txt` را از صفحهٔ انتشار دانلود کنید.
۲. سلامت فایل را با `Get-FileHash .\MultiNet-Setup.exe -Algorithm SHA256` بررسی کنید.
۳. فایل `MultiNet-Setup.exe` را اجرا کنید (یا از داخل برنامهٔ `0.1.4` آپدیت بزنید تا خودش Tray قدیمی را ببندد، نصب کند و `0.1.5` را دوباره باز کند).

### استفاده از نسخهٔ پرتابل
۱. فایل‌های `MultiNet-Portable.zip` و `SHA256.txt` را دانلود و با `Get-FileHash .\MultiNet-Portable.zip -Algorithm SHA256` بررسی کنید.
۲. نسخهٔ قبلی را از منوی کنار ساعت ببندید، کل ZIP را در یک پوشهٔ قابل‌نوشتن استخراج کنید و `MultiNet.exe` را اجرا کنید.
۳. برای ساخت میان‌بر دسکتاپ و منوی شروع از `Create-Desktop-Shortcut.bat` استفاده کنید.

---

Created by [Arash Helaleh](https://github.com/Arash219) · MIT License
