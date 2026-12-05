# 8BitDo Retro R8 Mouse Monitor

[![Version](https://img.shields.io/badge/Version-v1.1.0-0078D4?style=flat-square)](docs/releases/v1.1.0.md)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=flat-square&logo=windows)](https://github.com/generalfn27/R8MouseMonitor/releases)
[![.NET 10](https://img.shields.io/badge/.NET-10%20WPF-512BD4?style=flat-square&logo=dotnet)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0)
[![Network](https://img.shields.io/badge/Network-100%25%20Offline-18181B?style=flat-square)](#privacy--safety)
[![License](https://img.shields.io/badge/License-MIT%20(v1.1.0%20packages)-34D399?style=flat-square)](LICENSE)

A lightweight Windows 10/11 system-tray monitor and live control panel for the **8BitDo Retro R8 Mouse**, supporting **Wired USB-C**, **2.4 GHz USB receiver**, and **Bluetooth LE** with automatic tri-mode switching.

<p align="center">
  <img src="docs/screenshots/v1.1.0/overview-NEdition.png" alt="R8MouseMonitor v1.1.0 Overview in N Edition dark theme" width="420" />
  &nbsp;&nbsp;
  <img src="docs/screenshots/v1.1.0/overview-NEdition-light.png" alt="R8MouseMonitor v1.1.0 Overview in N Edition light theme" width="420" />
</p>

<p align="center">
  <strong>v1.1.0</strong> ·
  <a href="docs/releases/v1.1.0.md">Release notes</a> ·
  <a href="docs/theme-gallery.md">All 10 theme screenshots</a> ·
  <a href="docs/performance.md">Measured resource usage</a> ·
  <a href="docs/button-mapping.md">Button mapping guide</a> ·
  <a href="https://github.com/generalfn27/R8MouseMonitor/releases">Downloads</a>
</p>

---

## Theme Gallery (5 Palettes × Light, Dark & System)

Choose a color palette in **Settings → Appearance**. Each palette supports **Light**, **Dark**, and **System** (follows your Windows theme automatically).

<details>
<summary><strong>Click to view all 10 theme screenshots (Light &amp; Dark)</strong></summary>

| Palette | Light | Dark |
| --- | --- | --- |
| **N Edition** | [![N Edition, light](docs/screenshots/v1.1.0/overview-NEdition-light.png)](docs/screenshots/v1.1.0/overview-NEdition-light.png) | [![N Edition, dark](docs/screenshots/v1.1.0/overview-NEdition.png)](docs/screenshots/v1.1.0/overview-NEdition.png) |
| **C64 Edition** | [![C64 Edition, light](docs/screenshots/v1.1.0/overview-C64Edition-light.png)](docs/screenshots/v1.1.0/overview-C64Edition-light.png) | [![C64 Edition, dark](docs/screenshots/v1.1.0/overview-C64Edition.png)](docs/screenshots/v1.1.0/overview-C64Edition.png) |
| **Forest Wonder** | [![Forest Wonder, light](docs/screenshots/v1.1.0/overview-ForestWonder-light.png)](docs/screenshots/v1.1.0/overview-ForestWonder-light.png) | [![Forest Wonder, dark](docs/screenshots/v1.1.0/overview-ForestWonder.png)](docs/screenshots/v1.1.0/overview-ForestWonder.png) |
| **Xbox Edition** | [![Xbox Edition, light](docs/screenshots/v1.1.0/overview-XboxEdition-light.png)](docs/screenshots/v1.1.0/overview-XboxEdition-light.png) | [![Xbox Edition, dark](docs/screenshots/v1.1.0/overview-XboxEdition.png)](docs/screenshots/v1.1.0/overview-XboxEdition.png) |
| **Gears of War: E-Day** | [![Gears of War: E-Day, light](docs/screenshots/v1.1.0/overview-GearsOfWar-light.png)](docs/screenshots/v1.1.0/overview-GearsOfWar-light.png) | [![Gears of War: E-Day, dark](docs/screenshots/v1.1.0/overview-GearsOfWar.png)](docs/screenshots/v1.1.0/overview-GearsOfWar.png) |

</details>

Or open the full [Theme Gallery page](docs/theme-gallery.md).

---

## Features

- **Tri-Mode Auto-Switching:** Automatically detects and switches between **Wired USB-C**, **Bluetooth LE**, and **2.4 GHz Wireless** — including seamless Bluetooth switching even while your 2.4 GHz receiver stays plugged in.
- **Real Hardware Battery % & Voltage:** Displays live hardware battery percentage, battery voltage (`V`), charging status, and local battery history across all three modes, with low-battery Windows notifications at `20%` and `10%`.
- **Live Performance Controls & 6-Stage DPI Editor:**
  - Switch active DPI stages with one click, enable/disable stages (`S1–S6`), and customize DPI values (`50–26,000` DPI).
  - Direct shortcut from the **DPI switch** to customize its stage cycle.
  - Switch polling rate (`100 / 125 / 133 Hz` on Bluetooth, up to `4000 Hz` on 2.4 GHz, up to `8000 Hz` on USB-C).
  - Control Lift-Off Distance (`1 mm` / `2 mm`), Handedness (`Right` / `Left`), Scroll Direction (`Standard` / `Natural`), and 15-level Scroll Speed (`0–14`).
- **Button Mapping & Default Profiles *(new in v1.1.0)*:**
  - Read and stage supported wheel-click and side-button assignments over USB-C or the 2.4 GHz receiver, with **Reset to defaults** and reusable local templates via **Profiles → New default profile**. [Button mapping guide](docs/button-mapping.md)
- **Guided Diagnostics *(new in v1.1.0)*:**
  - Multi-sample responsiveness checks, sanitized diagnostic export, and detailed mapping suspension logging (`--diag-level 1`).
- **5 Themes in Light, Dark & System Modes *(new in v1.1.0)*:**
  - N Edition, C64 Edition, Forest Wonder, Xbox Edition, and Gears of War: E-Day.
- **Firmware Info & DPI OSD:** Shows your active onboard profile and Mouse/Dongle firmware versions, plus an optional 1.2-second corner **DPI OSD** when changing DPI via the mouse button.
- **Ultimate Software V2 Friendly:** Automatically pauses and releases the HID device handle whenever **8BitDo Ultimate Software V2** is running, then resumes when it closes.

---

## Measured Resource Usage (v1.1.0 Lite)

Measured on the packaged **v1.1.0 Lite** executable on Windows 11 x64 (Ryzen 7 5700G, 16 logical processors, .NET 10 Desktop Runtime). Values are medians with min–max ranges. [Full methodology & notes](docs/performance.md)

| Workload | CPU, whole machine (%) | CPU, one logical core (%) | Private Bytes (MB) | Working Set (MB) |
| --- | ---: | ---: | ---: | ---: |
| **Offline tray (window closed)** | **0.017%** (`0.012–0.022%`) | 0.273% (`0.195–0.351%`) | **21.8 MB** (`21.6–22.0 MB`) | **78.2 MB** (`78.0–78.3 MB`) |
| **Connected Battery page (2.4 GHz)** | **0.128%** | 2.043% | **89.3 MB** (`86.8–95.0 MB`) | **153.4 MB** (`151.7–160.3 MB`) |

> **Note on Windows memory metrics:** **Private Bytes** is memory committed privately to the process (~21.8 MB in the tray); **Working Set** is total resident memory including shared Windows/.NET pages (~78.2 MB in the tray). Actual usage varies with polling rate, open pages, and device activity.

---

## Download & Install

1. Download **v1.1.0** from [GitHub Releases](https://github.com/generalfn27/R8MouseMonitor/releases):
   - **`R8MouseMonitor-v1.1.0-win-x64-lite.zip`** (~725 KB) — lightweight package; requires the [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).
   - **`R8MouseMonitor-v1.1.0-win-x64-portable.zip`** (~67.2 MB) — self-contained; includes the .NET 10 Windows Desktop runtime with no extra install required.
2. *(Recommended)* Verify the download's SHA-256 hash against [v1.1.0 checksums](docs/releases/v1.1.0.md#sha-256-checksums):
   ```powershell
   Get-FileHash -Algorithm SHA256 .\R8MouseMonitor-v1.1.0-win-x64-lite.zip
   ```
3. Extract the ZIP to a folder of your choice and run **`R8MouseMonitor.exe`** — it starts in the Windows system tray (left-click the tray icon to open the monitor).
4. *(Optional)* Enable **Start with Windows** in **Settings** to launch automatically at sign-in.

---

## Privacy & Safety

- **100% Offline:** Makes zero network requests and collects zero telemetry.
- **No Administrator Privileges Required:** Runs completely in user space.
- **Unsigned Preview Notice:** The v1.1.0 binaries are unsigned; Windows SmartScreen may prompt on first launch. Always verify the SHA-256 checksum from the official release page.
- **Local Data Only:** Stores your preferences, profiles, and last hardware battery reading locally in `%LocalAppData%\R8MouseMonitor\`.

---

## Feedback & Bug Reports

Please open an issue in the [Issues](https://github.com/generalfn27/R8MouseMonitor/issues) tab and include:
- Your Windows version (10 / 11 x64)
- Connection mode (`USB-C`, `2.4 GHz`, or `Bluetooth LE`)
- Mouse and Dongle firmware versions shown in the app
- *(Optional)* A sanitized diagnostics export from **Diagnostics → Recovery & events**

---

## License

Each v1.1.0 release ZIP includes the project's `LICENSE.txt` (MIT) and applicable .NET runtime notices. See [LICENSE](LICENSE) for repository terms.

*8BitDo and Retro R8 are trademarks of 8BitDo Tech HK Ltd. This is an independent community companion tool and is not affiliated with or endorsed by 8BitDo.*
