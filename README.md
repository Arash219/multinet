# MultiNet for Windows

MultiNet helps you manage multiple internet connections, lock Windows traffic to a primary network with optional backup failover, and diagnose Wi-Fi, Bluetooth and USB receiver issues.

**Latest stable release** · **MultiNet 0.1.1** — [Download from Releases](https://github.com/Arash219/multinet/releases/latest)

## Quick Start

1. Download `MultiNet-Portable.zip` and `SHA256.txt` from the [Releases page](https://github.com/Arash219/multinet/releases/latest).
2. Verify checksum in PowerShell: `Get-FileHash .\MultiNet-Portable.zip -Algorithm SHA256`.
3. Exit any running instance from the system tray and extract the entire ZIP into a writable folder.
4. Run `MultiNet.exe`. Use `Create-Desktop-Shortcut.bat` to create desktop and Start Menu shortcuts.

## What's New in 0.1.1

- **Resumable Self-Updater & Shortcut Refresh:** Persists partial downloads (`.part`) and resumes via `HTTP Range` (`206`) across network drops and app restarts, extracts reliably with `tar.exe` (PowerShell fallback + 180s timeout), broadcasts live `extracting`/`applying` status to prevent freezes, stops running MultiNet processes and its standalone window cleanly before replacing old files, and refreshes Desktop/Start Menu (and enabled Startup) shortcuts automatically.
- **Network Lock (`service v5`):** Primary + optional backup (or strict no-backup blocking), fixed Wi-Fi → LAN failover, configurable failover delay (`0–120s`), and dual-route path diagram.
- **Redesigned Tray Network Panel:** Frameless popup anchored safely inside the taskbar working area, RTL/LTR mirrored switches, offline repair workflow, and cleaner error messages.
- **Wireless Peripheral Diagnostics:** Unified BLE mouse cards (`HID\{00001812-...}`), prominent Bluetooth RSSI quality banner (`dBm` + 4-bar meter), and on-demand 10-second mouse reception test with auto-stop monitoring.
- **Dashboard & Settings:** Bounded panel widths for wide displays (`1920px`/`2560px`) while keeping mobile (`390px`) overflow-free, plus instant-save virtual/VPN adapter toggle and clearer Startup status.

## راهنمای فارسی

آخرین نسخهٔ پایدار: **MultiNet 0.1.1** — [دریافت از صفحهٔ انتشار](https://github.com/Arash219/multinet/releases/latest)

۱. فایل‌های `MultiNet-Portable.zip` و `SHA256.txt` را از صفحهٔ انتشار دانلود کنید.
۲. سلامت فایل را با دستور `Get-FileHash .\MultiNet-Portable.zip -Algorithm SHA256` بررسی کنید.
۳. نسخهٔ قبلی را از منوی کنار ساعت ببندید، کل ZIP را در یک پوشهٔ قابل‌نوشتن استخراج کنید و `MultiNet.exe` را اجرا کنید.
۴. برای ساخت میان‌بر دسکتاپ و منوی شروع از `Create-Desktop-Shortcut.bat` استفاده کنید.
۵. از این نسخه به بعد، به‌روزرسان خودکار دانلودهای ناقص را از ادامه می‌گیرد، در مرحلهٔ استخراج گیر نمی‌کند، برنامه را کامل می‌بندد و جایگزین می‌کند و میان‌بر جدید را جایگزین میان‌بر قدیمی می‌سازد.

---

Created by [Arash Helaleh](https://github.com/Arash219) · MIT License