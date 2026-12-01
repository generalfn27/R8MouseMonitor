# 8BitDo Retro R8 Mouse Monitor

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=flat-square&logo=windows)](https://github.com/generalfn27/R8MouseMonitor/releases)
[![.NET 10](https://img.shields.io/badge/.NET-10%20WPF-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
[![Network](https://img.shields.io/badge/Network-100%25%20Offline-18181B?style=flat-square)](#privacy--safety)
[![License](https://img.shields.io/badge/License-Freeware-34D399?style=flat-square)](LICENSE)

A lightweight Windows 10/11 system-tray monitor and live control panel for the **8BitDo Retro R8 Mouse**, supporting **Wired USB-C**, **2.4 GHz USB receiver**, and **Bluetooth LE** with automatic tri-mode switching.

<p align="center">
  <img src="docs/screenshots/flyout-online.png" alt="R8 flyout showing live battery, voltage and settings over 2.4 GHz" width="310" />
  &nbsp;&nbsp;&nbsp;&nbsp;
  <img src="docs/screenshots/flyout-charging.png" alt="R8 flyout showing the read-only dock charging status" width="310" />
</p>

## Features

- **Tri-Mode Auto-Switching:** Automatically detects and switches between **Wired USB-C**, **Bluetooth LE**, and **2.4 GHz Wireless** — including seamless Bluetooth switching even when your 2.4 GHz receiver stays plugged in.
- **Real Hardware Battery % & Voltage:** Displays live hardware battery percentage, battery voltage (`V`), and charging status across all three modes, with low-battery Windows notifications at `20%` and `10%`.
- **Live Settings & Inline 6-Stage DPI Editor:**
  - Switch active DPI stages with one click, or click **Edit** to enable/disable stages (`S1–S6`) and customize DPI values (`50–26,000` DPI).
  - Switch polling rate (`100 / 125 / 133 Hz` on Bluetooth, up to `4000 Hz` on 2.4 GHz, up to `8000 Hz` on USB-C).
  - Control Lift-Off Distance (`1 mm` / `2 mm`), Handedness (`Right` / `Left`), Scroll Direction (`Standard` / `Natural`), and 15-level Scroll Speed (`0–14`).
- **Firmware Info & DPI OSD:** Shows your active onboard profile and Mouse/Dongle firmware versions, plus an optional 1.2-second corner **DPI OSD** when changing DPI via the mouse button.
- **Ultimate Software V2 Friendly:** Automatically pauses and releases the device handle whenever **8BitDo Ultimate Software V2** is running, then resumes when it closes.
- **Ultra-Lightweight:** ~301 KB single-file executable, ~16 MiB idle RAM, `< 0.1%` idle CPU.

## Download & Install

1. Download the latest release from [GitHub Releases](https://github.com/generalfn27/R8MouseMonitor/releases):
   - **`R8MouseMonitor-v1.0.0-win-x64-lite.exe`** — requires the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
2. Run `R8MouseMonitor.exe` — it appears in your Windows system tray (click the tray icon to open the flyout).
3. *(Optional)* Check **Start with Windows** in the flyout footer to launch automatically at sign-in.

## Privacy & Safety

- **100% Offline:** Makes zero network requests and collects zero telemetry.
- **No Administrator Privileges Required:** Runs completely in user space.
- **Local Data Only:** Saves your last hardware battery reading and OSD preference in `%LocalAppData%\R8MouseMonitor\state.json` and local voltage/percentage transitions in `%LocalAppData%\R8MouseMonitor\battery-history.jsonl`.

## Feedback & Bug Reports

Please open an issue in the [Issues](https://github.com/generalfn27/R8MouseMonitor/issues) tab and include your Windows version, connection mode (USB-C / 2.4 GHz / Bluetooth), and Mouse/Dongle firmware versions shown in the flyout.

## License

Copyright (c) 2026 generalfn27. All rights reserved. See [LICENSE](LICENSE) for terms.
*8BitDo is a trademark of 8BitDo Tech HK Ltd. This is an independent community companion tool.*
