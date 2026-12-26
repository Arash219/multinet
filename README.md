# MultiNet for Windows

MultiNet helps you manage multiple internet connections, lock Windows traffic to a primary network with optional backup failover, and diagnose Wi-Fi, Bluetooth and USB receiver issues.

**Latest stable release** · **MultiNet 0.1.6** — [Download from Releases](https://github.com/Arash219/multinet/releases/latest)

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

## What's New in 0.1.6

- **Complete Connection Repair & Reset Overhaul (`serviceRevision: 9`):** Inspects, resets to automatic defaults, and re-verifies manual **IPv4/IPv6 DNS** on all connected and disconnected physical adapters (even when Internet/DNS responds), **static IPv4/IPv6 addresses, manual gateways, and manual metrics** (`ActiveStore` and `PersistentStore`) before DNS, MultiNet settings (`customDns.clearCache()` + `runSmartBalance()`), disabled adapters & Wi-Fi auto-connect, HKCU proxy/PAC & `WinHTTP`, and connected native Windows VPNs. Honestly warns if a background app re-applies static DNS.
- **Two-Tier Progressive Reset Flow:** After Tier 1 finishes (no reboot needed), MultiNet asks whether your Internet is fixed. Only if you answer no and explicitly confirm the restart warning does Tier 2 run `netsh winsock reset` and `netsh int ip/ipv6 reset` (never reboots Windows automatically).
- **Redesigned Repair UI & Direct `View Network Connections (ncpa.cpl)` Shortcut:** New card-based repair UI with semantic outcome pills (`Auto` / `Fixed` / `Review`) and inline themed confirmation in both the tray popup and web dashboard (`Settings -> Network recovery`), plus a direct `View Network Connections` button in the tray header, tray right-click menu (works offline), and dashboard repair card.
- Includes everything from `0.1.5` and `0.1.4`: automatic relaunch after silent installer updates, fast Network Lock unlock/swap, one-click Primary/Backup priority swap, freeze-resistant portable self-updater, dual storage, native C# launcher, System Health & Permissions tab (19 checks), and redacted GitHub bug reports.

> Note: Executables are not yet Authenticode-signed, so Windows SmartScreen may show a prompt on first launch. All release files are scanned cleanly with Windows Defender.

## راهنمای فارسی

آخرین نسخهٔ پایدار: **MultiNet 0.1.6** — [دریافت از صفحهٔ انتشار](https://github.com/Arash219/multinet/releases/latest)

### نصب با نصاب ویندوز (پیشنهادی)
۱. فایل‌های `MultiNet-Setup.exe` و `SHA256.txt` را از صفحهٔ انتشار دانلود کنید.
۲. سلامت فایل را با `Get-FileHash .\MultiNet-Setup.exe -Algorithm SHA256` بررسی کنید.
۳. فایل `MultiNet-Setup.exe` را اجرا کنید (یا از داخل برنامهٔ `0.1.5` آپدیت بزنید تا خودش Tray قدیمی را ببندد، نصب کند و `0.1.6` را دوباره باز کند).

### استفاده از نسخهٔ پرتابل
۱. فایل‌های `MultiNet-Portable.zip` و `SHA256.txt` را دانلود و با `Get-FileHash .\MultiNet-Portable.zip -Algorithm SHA256` بررسی کنید.
۲. نسخهٔ قبلی را از منوی کنار ساعت ببندید، کل ZIP را در یک پوشهٔ قابل‌نوشتن استخراج کنید و `MultiNet.exe` را اجرا کنید.
۳. برای ساخت میان‌بر دسکتاپ و منوی شروع از `Create-Desktop-Shortcut.bat` استفاده کنید.

---

Created by [Arash Helaleh](https://github.com/Arash219) · MIT License