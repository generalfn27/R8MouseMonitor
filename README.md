# 8BitDo Retro R8 Mouse Monitor

[![Version](https://img.shields.io/badge/Version-v1.3.0-B92F35?style=flat-square)](docs/releases/v1.3.0.md)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0078D4?style=flat-square&logo=windows)](https://github.com/generalfn27/R8MouseMonitor/releases/tag/v1.3.0)
[![Network](https://img.shields.io/badge/100%25%20Offline-No%20Tracking-18181B?style=flat-square)](#safe--100-offline)
[![License: MIT](https://img.shields.io/badge/License-MIT-34D399?style=flat-square)](LICENSE)

A lightweight, 100% offline Windows 10/11 tray app for the **8BitDo Retro R8 Mouse**. See your real 1% calibrated battery level and mobile-style usage graph, switch DPI and mouse settings in seconds, automate per-app profiles with zero added latency, remap side buttons, and run pro sensor & switch calibration — works over **USB-C**, **2.4 GHz wireless dongle**, and **Bluetooth**.

<p align="center">
  <img src="docs/screenshots/v1.3.0/overview-NEdition-dark.png" alt="R8MouseMonitor v1.3.0 Overview in N Edition dark theme (live 2.4 GHz hardware)" width="430" />
  &nbsp;&nbsp;
  <img src="docs/screenshots/v1.3.0/overview-NEdition-light.png" alt="R8MouseMonitor v1.3.0 Overview in N Edition light theme (live 2.4 GHz hardware)" width="430" />
</p>

<p align="center">
  <strong>v1.3.0</strong> ·
  <a href="https://github.com/generalfn27/R8MouseMonitor/releases/tag/v1.3.0">Download</a> ·
  <a href="#quick-start-plug--play">Quick Start</a> ·
  <a href="docs/theme-gallery.md">All 10 Theme Screenshots</a> ·
  <a href="docs/button-mapping.md">Button Mapping Guide</a> ·
  <a href="docs/releases/v1.3.0.md">Release Notes</a>
</p>

> [!NOTE]
> **Custom Firmware (`v1.4`) Notice:** **`v1.3.0`** runs entirely on **untouched stock 8BitDo Retro R8 firmware** (Mouse FW `11.03` / 2.4 GHz Dongle FW `10.14`) and never flashes your mouse. Custom firmware (`v1.4`) is currently **in development and not retail-installable yet**.

---

## Quick Start (Plug & Play)

No installer needed — choose the Portable ZIP or Lite EXE, verify the checksum, and run.

### Step 1: Download
Go to the [v1.3.0 Release page](https://github.com/generalfn27/R8MouseMonitor/releases/tag/v1.3.0) and pick **one** of these two packages:

- **Portable (Recommended):** [`R8MouseMonitor-Portable-v1.3.0-win-x64.zip`](https://github.com/generalfn27/R8MouseMonitor/releases/download/v1.3.0/R8MouseMonitor-Portable-v1.3.0-win-x64.zip) (~67 MB)
  - Includes the .NET 10 runtime and works right out of the box. Nothing else to install.
- **Lite (Smallest download):** [`R8MouseMonitor-Lite-v1.3.0-win-x64.exe`](https://github.com/generalfn27/R8MouseMonitor/releases/download/v1.3.0/R8MouseMonitor-Lite-v1.3.0-win-x64.exe) (~3.0 MB)
  - Standalone executable — nothing to unzip. Requires the free [x64 .NET 10 Desktop Runtime](https://dotnet.microsoft.com/en-us/download/dotnet/10.0).

### Step 2: Verify & Run
1. **Verify the checksum:** The app is free, community-made, and unsigned, so verify your download against [`SHA256SUMS.txt`](https://github.com/generalfn27/R8MouseMonitor/releases/download/v1.3.0/SHA256SUMS.txt) before running either package.
2. **Launch the app:**
   - **Portable:** Right-click `R8MouseMonitor-Portable-v1.3.0-win-x64.zip`, click **Extract All...**, open the extracted folder, and run **`R8MouseMonitor.exe`**.
   - **Lite:** Run **`R8MouseMonitor-Lite-v1.3.0-win-x64.exe`** directly — there is nothing to unzip.
   - *Seeing a Windows SmartScreen popup?* Click **More info** → **Run anyway** after confirming the SHA-256 hash matches.
3. Look in the **bottom-right corner of your Windows taskbar** (the system tray) and click the mouse icon to open the quick flyout.

### Step 3: Everyday Use
- **See battery anytime:** Smooth 1% calibrated battery readout (with raw stock 5% + `mV` shown transparently). The tray icon shifts color with your battery level (blue while charging, green > 40%, amber 21–40%, red ≤ 20%), plus low-battery alerts at 20% and 10% and an optional **80% Li-ion longevity charge alert**.
- **Change mouse settings:** Click the tray icon → **Open R8 Monitor** → **Mouse** to switch DPI stages, edit up to 6 stages (`50–26,000` DPI), change polling rate (`250–4000 Hz` wireless / up to `8000 Hz` USB-C), scroll speed, scroll direction, handedness, or lift-off distance.
- **Auto-switch profiles per game or app:** Open **Profiles → Auto-switching** to automatically switch DPI, polling rate, lift-off distance, and Windows scroll lines when you open a game — with **0.00 ms added mouse latency**.
- **Remap buttons:** Open **Mouse → Button mapping** (on USB-C or 2.4 GHz dongle) to remap side buttons or wheel click with durable post-settle verification. [Button mapping guide](docs/button-mapping.md)
- **Pick a theme:** Open **Settings → Appearance** to choose any of the 5 Retro R8 hardware editions in Dark, Light, or System mode.
- **Upgrading from v1.2.0 or v1.1.0?** Exit the running tray app, replace the executable (or extract the new Portable ZIP), and launch `v1.3.0` — all your existing history, settings, and profiles in `%LocalAppData%\R8MouseMonitor\` are kept automatically.
- **Using 8BitDo Ultimate Software V2?** No problem — R8 Mouse Monitor automatically pauses while Ultimate Software is open and resumes when you close it.

---

## All 10 Hardware-Edition Themes (Real Live `v1.3.0` Captures)

Match your mouse edition or your desktop style in **Settings → Appearance** (Dark, Light, or System). Every screenshot below is captured live from a physical Retro R8 (`FW 11.03` / `Dongle 10.14`) — zero simulated data.

<details open>
<summary><strong>Browse all 5 Hardware Editions × Dark &amp; Light (10 Themes)</strong></summary>

| Hardware Edition | Dark | Light |
| --- | --- | --- |
| **N Edition** | [![N Edition, dark](docs/screenshots/v1.3.0/overview-NEdition-dark.png)](docs/screenshots/v1.3.0/overview-NEdition-dark.png) | [![N Edition, light](docs/screenshots/v1.3.0/overview-NEdition-light.png)](docs/screenshots/v1.3.0/overview-NEdition-light.png) |
| **C64 Edition** | [![C64 Edition, dark](docs/screenshots/v1.3.0/overview-C64Edition-dark.png)](docs/screenshots/v1.3.0/overview-C64Edition-dark.png) | [![C64 Edition, light](docs/screenshots/v1.3.0/overview-C64Edition-light.png)](docs/screenshots/v1.3.0/overview-C64Edition-light.png) |
| **Forest Wonder** | [![Forest Wonder, dark](docs/screenshots/v1.3.0/overview-ForestWonder-dark.png)](docs/screenshots/v1.3.0/overview-ForestWonder-dark.png) | [![Forest Wonder, light](docs/screenshots/v1.3.0/overview-ForestWonder-light.png)](docs/screenshots/v1.3.0/overview-ForestWonder-light.png) |
| **Xbox Edition** | [![Xbox Edition, dark](docs/screenshots/v1.3.0/overview-XboxEdition-dark.png)](docs/screenshots/v1.3.0/overview-XboxEdition-dark.png) | [![Xbox Edition, light](docs/screenshots/v1.3.0/overview-XboxEdition-light.png)](docs/screenshots/v1.3.0/overview-XboxEdition-light.png) |
| **Gears of War: E-Day** | [![Gears of War: E-Day, dark](docs/screenshots/v1.3.0/overview-GearsOfWar-dark.png)](docs/screenshots/v1.3.0/overview-GearsOfWar-dark.png) | [![Gears of War: E-Day, light](docs/screenshots/v1.3.0/overview-GearsOfWar-light.png)](docs/screenshots/v1.3.0/overview-GearsOfWar-light.png) |

</details>

Or open the full [Theme Gallery page](docs/theme-gallery.md).

---

## Feature & UI Gallery

### Tray Flyout (Dark & Light)

Click the taskbar icon for instant 1% calibrated battery, one-click DPI & polling rate switching, 1-click **Pause / Resume Auto**, and **Quick Profile Preview**.

| Tray Flyout — Dark | Tray Flyout — Light |
| :---: | :---: |
| <a href="docs/screenshots/v1.3.0/flyout-tray-dark.png"><img src="docs/screenshots/v1.3.0/flyout-tray-dark.png" alt="R8MouseMonitor v1.3.0 Tray Flyout (Dark)" width="320" /></a> | <a href="docs/screenshots/v1.3.0/flyout-tray-light.png"><img src="docs/screenshots/v1.3.0/flyout-tray-light.png" alt="R8MouseMonitor v1.3.0 Tray Flyout (Light)" width="320" /></a> |

### Mobile-Style Battery Graph & Session Tracking

Borderless iOS/Android-inspired twin-panel rounded bar chart (`Battery Level` + `Δ mV` activity strip, tap any bar to filter) with grouped inset **Recent sessions** showing exact duration, calibrated 1% drop, voltage delta, and real `mV/h` drain rate.

| Battery Graph & 1% Calibration | Recent Sessions & Drain Breakdown |
| :---: | :---: |
| [![Mobile-Style Battery Graph](docs/screenshots/v1.3.0/battery-analytics.png)](docs/screenshots/v1.3.0/battery-analytics.png) | [![Recent Battery Sessions](docs/screenshots/v1.3.0/battery-sessions.png)](docs/screenshots/v1.3.0/battery-sessions.png) |

### Mouse Performance & Live Button Mapping

| Mouse Settings & 6-Stage DPI | Live Verified Button Mapping |
| :---: | :---: |
| [![Mouse Performance](docs/screenshots/v1.3.0/mouse-performance.png)](docs/screenshots/v1.3.0/mouse-performance.png) | [![Button Mapping](docs/screenshots/v1.3.0/mouse-button-mapping.png)](docs/screenshots/v1.3.0/mouse-button-mapping.png) |

### Profiles, Quick Presets & Per-App Auto-Switching

| Local Profiles & Quick Presets | Per-App Auto-Switching Rules |
| :---: | :---: |
| [![Profiles & Quick Presets](docs/screenshots/v1.3.0/profiles-presets.png)](docs/screenshots/v1.3.0/profiles-presets.png) | [![Per-App Auto-Switching](docs/screenshots/v1.3.0/profiles-autoswitch.png)](docs/screenshots/v1.3.0/profiles-autoswitch.png) |

### Mouse Tester & Pro Calibration Suite

| Mouse Tester (Raw Input Capture) | Pro Calibration & Hardware Health |
| :---: | :---: |
| [![Mouse Tester Capture](docs/screenshots/v1.3.0/mouse-tester-capture.png)](docs/screenshots/v1.3.0/mouse-tester-capture.png) | [![Mouse Tester Calibration](docs/screenshots/v1.3.0/mouse-tester-calibration.png)](docs/screenshots/v1.3.0/mouse-tester-calibration.png) |

### Settings, 1-Click Backup & View-Only Firmware Safety

| Settings & Appearance | Firmware & Recovery (View-Only Safety) |
| :---: | :---: |
| [![Settings](docs/screenshots/v1.3.0/settings.png)](docs/screenshots/v1.3.0/settings.png) | [![Firmware & Recovery](docs/screenshots/v1.3.0/firmware-recovery.png)](docs/screenshots/v1.3.0/firmware-recovery.png) |

---

## What's New & What It Can Do (`v1.3.0`)

- **Automatic Tri-Mode Switching:** Seamlessly switches between **USB-C**, **2.4 GHz wireless**, and **Bluetooth LE** — even when your 2.4 GHz dongle stays plugged in.
- **1% Calibrated Battery & Mobile-Style Analytics:** Self-learning voltage calibration, borderless twin-panel bar chart (`Battery Level` + `Δ mV`), exact `Recent sessions` breakdown, per-polling-rate wireless runtime comparison (`1000 Hz` vs `2000 Hz` vs `4000 Hz`), and optional 80% longevity charge target alerts.
- **Zero-Latency Per-App Auto-Profiles & Global Hotkeys:** Event-driven foreground app detection (`0.00 ms` added click/motion latency, zero mouse hooks), one-shot **Pick running app…** selector, **Quick Activity Presets** (`Competitive`, `Gaming`, `Everyday`, `Endurance`), global profile hotkeys with focus-safe OSD, and 1-click **Pause / Resume Auto** in the tray flyout.
- **Adaptive Battery Power Saver (2.4 GHz):** Automatically steps polling rate down when battery gets low and restores your usual speed when plugged in — with a **Keep full speed during games** lock.
- **Windows Pointer Precision Guardian & Optional Raw Accel Sync:** Keeps Windows pointer speed at **`6/11`** with **Enhance pointer precision OFF** during matched games (anti-cheat safe, restored on exit), per-app scroll wheel lines, and strictly opt-in Raw Accel per-profile sync.
- **Pro Calibration & Hardware Health Suite:** Live eDPI & `cm/360°` converter, Grip-Tilt angle estimator, True CPI ruler deviation tester, Kailh switch chatter detector, Scroll bounce detector, 2.4 GHz RF micro-stutter score, and 1-click sanitized **Copy calibration summary**.
- **Full Mouse Controls & Durable Button Mapping:** 6-stage DPI (`50–26,000`), polling rate (`100–133 Hz` BLE, up to `4000 Hz` 2.4 GHz, up to `8000 Hz` USB-C), Lift-Off Distance (`1 mm` / `2 mm`), Left/Right Handed mode, Scroll Direction & Speed (`0–14`), verified side-button/wheel remapping, and 2-chunk onboard profile names.
- **1-Click Portable Backup & Restore:** Back up and restore all your local profiles, auto-switch rules, and settings in one portable JSON bundle.

See the complete changelog in [v1.3.0 Release Notes](docs/releases/v1.3.0.md) (previous releases: [v1.2.0](docs/releases/v1.2.0.md) · [v1.1.0](docs/releases/v1.1.0.md)).

---

## Very Light on Your PC

Measured on Windows 11 x64 (Ryzen 7 5700G, 16 logical processors, .NET 10 Desktop Runtime). Lazy WPF initialization keeps tray-only footprint tiny with **`0.00 ms`** added mouse latency. [Historical v1.1.0 benchmark details](docs/performance.md)

| What the app is doing | CPU Usage | Memory (Private) | Memory (Working Set) |
| --- | ---: | ---: | ---: |
| **Lite — sitting in the taskbar (window closed)** | **~0.011–0.017%** | **16.80 MiB** | **8.28 MiB** (trimmed) |
| **Portable — sitting in the taskbar (window closed)** | **~0.011–0.017%** | **18.47–21.54 MiB** | — |

*Actual usage varies slightly with polling rate, open pages, and Windows configuration.*

---

## Safe & 100% Offline

- **No Internet Required:** Never connects to the internet and never collects or sends telemetry.
- **No Admin Rights Needed:** Runs as a normal user app — no kernel drivers or system modifications installed.
- **View-Only Firmware Safety:** Never flashes or modifies mouse firmware.
- **Easy to Uninstall:** Exit the app from the tray icon and delete the folder. Your local data lives in `%LocalAppData%\R8MouseMonitor\`.

<details>
<summary><strong>Verify v1.3.0 download checksums (SHA-256)</strong></summary>

Because release binaries are unsigned, verify your download against [`SHA256SUMS.txt`](https://github.com/generalfn27/R8MouseMonitor/releases/download/v1.3.0/SHA256SUMS.txt):

```powershell
Get-FileHash .\R8MouseMonitor-Lite-v1.3.0-win-x64.exe -Algorithm SHA256
Get-FileHash .\R8MouseMonitor-Portable-v1.3.0-win-x64.zip -Algorithm SHA256
```

```text
9C6E5D7306E76FEEAC14D91596572DB0175F99F92DC2CAA608EC119BD3009A53  R8MouseMonitor-Lite-v1.3.0-win-x64.exe
9CF0AA05DE2DDC8D4EB3BDD56701B11D8286CC20F0E679DBDE1144F51AEE6B7C  R8MouseMonitor-Portable-v1.3.0-win-x64.zip
```

</details>

---

## Need Help or Found a Bug?

Open a post in the [Issues](https://github.com/generalfn27/R8MouseMonitor/issues) tab and include:
- Your Windows version (Windows 10 or 11)
- How your mouse is connected (`USB-C`, `2.4 GHz`, or `Bluetooth`)
- Your Mouse and Dongle firmware versions (shown in **Overview** and **Firmware & Recovery**)

---

## License

MIT License — see [LICENSE](LICENSE). The Portable ZIP includes `LICENSE`.

*8BitDo and Retro R8 are trademarks of 8BitDo Tech HK Ltd. This is an independent open-source community tool and is not affiliated with or endorsed by 8BitDo.*
