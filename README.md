# 8BitDo Retro R8 Mouse Monitor

[![Version](https://img.shields.io/badge/Version-v1.1.0-0078D4?style=flat-square)](docs/releases/v1.1.0.md)
[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011-0078D4?style=flat-square&logo=windows)](https://github.com/generalfn27/R8MouseMonitor/releases)
[![Network](https://img.shields.io/badge/100%25%20Offline-No%20Tracking-18181B?style=flat-square)](#safe--100-offline)

A tiny, fast Windows tray app for the **8BitDo Retro R8 Mouse**. See your real battery level at a glance, change DPI and mouse settings in seconds, and remap side buttons — works over **USB-C**, **2.4 GHz wireless dongle**, and **Bluetooth**.

<p align="center">
  <img src="docs/screenshots/v1.1.0/overview-NEdition.png" alt="R8MouseMonitor v1.1.0 in N Edition dark theme" width="420" />
  &nbsp;&nbsp;
  <img src="docs/screenshots/v1.1.0/overview-NEdition-light.png" alt="R8MouseMonitor v1.1.0 in N Edition light theme" width="420" />
</p>

<p align="center">
  <strong>v1.1.0</strong> ·
  <a href="https://github.com/generalfn27/R8MouseMonitor/releases">Download</a> ·
  <a href="#quick-start-plug--play">Quick Start</a> ·
  <a href="docs/theme-gallery.md">All 10 Theme Screenshots</a> ·
  <a href="docs/button-mapping.md">Button Mapping Guide</a> ·
  <a href="docs/releases/v1.1.0.md">Release Notes</a>
</p>

---

## Quick Start (Plug & Play)

No installer needed — just download, unzip, and run.

### Step 1: Download the ZIP
Go to the [Releases page](https://github.com/generalfn27/R8MouseMonitor/releases) and pick **one** of these two files:

- **Easiest (Recommended):** `R8MouseMonitor-v1.1.0-win-x64-portable.zip` (~67 MB)
  - Works right out of the box. Nothing else to install.
- **Smallest download:** `R8MouseMonitor-v1.1.0-win-x64-lite.zip` (~725 KB)
  - Tiny file size, requires the free [.NET 10 Desktop Runtime (x64)](https://dotnet.microsoft.com/en-us/download/dotnet/10.0) if you don't already have it.

### Step 2: Unzip & Run
1. Right-click the downloaded `.zip` file and click **Extract All...**
2. Open the extracted folder and double-click **`R8MouseMonitor.exe`**.
   - *First time seeing a blue Windows SmartScreen popup?* Click **More info** → **Run anyway**. (The app is free, community-made, and unsigned.)
3. Look in the **bottom-right corner of your Windows taskbar** (the system tray) and click the mouse icon to open the app.

### Step 3: Everyday Use
- **See battery anytime:** The taskbar icon changes color with your battery level (blue while charging, green > 40%, amber 21–40%, red ≤ 20%). You also get Windows low-battery alerts at 20% and 10%.
- **Change mouse settings:** Click the tray icon → **Mouse** to switch DPI stages, edit DPI values (50–26,000), change polling rate, scroll speed, scroll direction, handedness, or lift-off distance.
- **Remap buttons:** Open **Mouse → Button mapping** (on USB-C or 2.4 GHz dongle) to change your side buttons or wheel click. [Simple button mapping guide](docs/button-mapping.md)
- **Pick a theme:** Open **Settings → Appearance** to choose from 5 Retro R8 themes in Light, Dark, or Automatic (follows Windows).
- **Auto-start with Windows:** Turn on **Start with Windows** in **Settings** so it launches automatically when you turn on your PC.
- **Using 8BitDo Ultimate Software V2?** No problem — R8 Mouse Monitor automatically pauses while Ultimate Software is open and resumes when you close it.

---

## Feature Showcase

| New Tray Flyout | Mouse Tester (Polling Rate & A/B Compare) |
| :---: | :---: |
| [![New v1.1.0 Tray Flyout](docs/screenshots/v1.1.0/flyout-tray-dark.png)](docs/screenshots/v1.1.0/flyout-tray-dark.png)<br>*Click the taskbar icon for instant battery %, DPI, polling rate, and quick profiles.* | [![Mouse Tester with live polling-rate graph and A/B comparison](docs/screenshots/v1.1.0/mouse-tester.png)](docs/screenshots/v1.1.0/mouse-tester.png)<br>*Record and compare polling-rate stability (e.g., 4000 Hz 2.4 GHz vs. 1000 Hz USB-C).* |

| Mouse Settings & 6-Stage DPI | Button Mapping | Battery & Voltage History |
| :---: | :---: | :---: |
| [![Mouse Performance and DPI stages](docs/screenshots/v1.1.0/mouse-performance-xbox.png)](docs/screenshots/v1.1.0/mouse-performance-xbox.png) | [![Button mapping editor](docs/screenshots/v1.1.0/mouse-button-mapping.png)](docs/screenshots/v1.1.0/mouse-button-mapping.png) | [![Battery and voltage history charts](docs/screenshots/v1.1.0/battery-history.png)](docs/screenshots/v1.1.0/battery-history.png) |

### Xbox Edition: Right-Handed vs. Left-Handed

The app matches the real physical sides of the **8BitDo Retro R8 Xbox Edition** — showing the **Red & Green** side buttons in Right-Handed mode, and flipping to the **Blue & Orange** side buttons in Left-Handed mode:

| Right-Handed Mode (Physical Left Side — Red & Green) | Left-Handed Mode (Physical Right Side — Blue & Orange) |
| :---: | :---: |
| [![Xbox Edition Right-Handed mode showing Red and Green side buttons](docs/screenshots/v1.1.0/overview-XboxEdition-light.png)](docs/screenshots/v1.1.0/overview-XboxEdition-light.png) | [![Xbox Edition Left-Handed mode showing Blue and Orange side buttons](docs/screenshots/v1.1.0/overview-xbox-left-handed.png)](docs/screenshots/v1.1.0/overview-xbox-left-handed.png) |

---

## All 5 Theme Colors (Light & Dark)

Match your mouse edition or your desktop style in **Settings → Appearance** (Light, Dark, or System).

<details>
<summary><strong>Click here to view all 10 theme screenshots</strong></summary>

| Theme | Light | Dark |
| --- | --- | --- |
| **N Edition** | [![N Edition, light](docs/screenshots/v1.1.0/overview-NEdition-light.png)](docs/screenshots/v1.1.0/overview-NEdition-light.png) | [![N Edition, dark](docs/screenshots/v1.1.0/overview-NEdition.png)](docs/screenshots/v1.1.0/overview-NEdition.png) |
| **C64 Edition** | [![C64 Edition, light](docs/screenshots/v1.1.0/overview-C64Edition-light.png)](docs/screenshots/v1.1.0/overview-C64Edition-light.png) | [![C64 Edition, dark](docs/screenshots/v1.1.0/overview-C64Edition.png)](docs/screenshots/v1.1.0/overview-C64Edition.png) |
| **Forest Wonder** | [![Forest Wonder, light](docs/screenshots/v1.1.0/overview-ForestWonder-light.png)](docs/screenshots/v1.1.0/overview-ForestWonder-light.png) | [![Forest Wonder, dark](docs/screenshots/v1.1.0/overview-ForestWonder.png)](docs/screenshots/v1.1.0/overview-ForestWonder.png) |
| **Xbox Edition** | [![Xbox Edition, light](docs/screenshots/v1.1.0/overview-XboxEdition-light.png)](docs/screenshots/v1.1.0/overview-XboxEdition-light.png) | [![Xbox Edition, dark](docs/screenshots/v1.1.0/overview-XboxEdition.png)](docs/screenshots/v1.1.0/overview-XboxEdition.png) |
| **Gears of War: E-Day** | [![Gears of War: E-Day, light](docs/screenshots/v1.1.0/overview-GearsOfWar-light.png)](docs/screenshots/v1.1.0/overview-GearsOfWar-light.png) | [![Gears of War: E-Day, dark](docs/screenshots/v1.1.0/overview-GearsOfWar.png)](docs/screenshots/v1.1.0/overview-GearsOfWar.png) |

</details>

Or open the full [Theme Gallery page](docs/theme-gallery.md).

---

## What It Can Do

- **Automatic Tri-Mode Switching:** Seamlessly switches between **USB-C**, **2.4 GHz wireless**, and **Bluetooth** — even when your 2.4 GHz dongle stays plugged in.
- **Live Battery % & Voltage:** Real hardware battery readings, charging status, battery history, and low-battery alerts at `20%` and `10%`.
- **Full Mouse Controls:**
  - Switch DPI stages with one click or customize all 6 stages (`50–26,000` DPI).
  - Change polling rate (`100–133 Hz` on Bluetooth, up to `4000 Hz` on 2.4 GHz, up to `8000 Hz` on USB-C).
  - Adjust Lift-Off Distance (`1 mm` / `2 mm`), Left/Right Handed mode, Scroll Direction, and Scroll Speed (`0–14`).
- **Button Mapping & Profiles *(new in v1.1.0)*:** Remap side buttons and wheel click, reset to defaults with one click, and save your own profiles.
- **On-Screen DPI Pop-up:** Optional quick corner pop-up when you change DPI using the button on your mouse.
- **Mouse & Receiver Firmware Info:** View your mouse and dongle firmware versions right inside the app.

---

## Very Light on Your PC

Tested with the **v1.1.0 Lite** app on Windows 11 (Ryzen 7 5700G). When sitting in your taskbar, it uses almost zero CPU and very little memory. [See full test details](docs/performance.md)

| What the app is doing | CPU Usage | Memory (Private) | Memory (Total with shared Windows files) |
| --- | ---: | ---: | ---: |
| **Running in the taskbar (window closed)** | **0.017%** | **21.8 MB** | **78.2 MB** |
| **Window open on Battery page (2.4 GHz)** | **0.128%** | **89.3 MB** | **153.4 MB** |

*Actual usage can vary slightly depending on your mouse polling rate, open pages, and Windows setup.*

---

## Safe & 100% Offline

- **No Internet Required:** Never connects to the internet and never collects or sends any data.
- **No Admin Rights Needed:** Runs as a normal user app — no drivers or system changes installed.
- **Easy to Uninstall:** Just close the app from the tray icon and delete the folder. Your settings are saved locally in `%LocalAppData%\R8MouseMonitor\`.

<details>
<summary>Optional: Verify download checksums (SHA-256)</summary>

If you want to verify your downloaded ZIP file matches the official release, see the [v1.1.0 checksums](docs/releases/v1.1.0.md#optional-verify-your-download-sha-256).

</details>

---

## Need Help or Found a Bug?

Open a post in the [Issues](https://github.com/generalfn27/R8MouseMonitor/issues) tab and let us know:
- Your Windows version (Windows 10 or 11)
- How your mouse is connected (`USB-C`, `2.4 GHz`, or `Bluetooth`)
- Your Mouse and Dongle firmware versions (shown in the app)

---

## License

Each v1.1.0 ZIP includes `LICENSE.txt` (MIT) and standard .NET notices. See [LICENSE](LICENSE) for repository terms.

*8BitDo and Retro R8 are trademarks of 8BitDo Tech HK Ltd. This is an independent community tool and is not affiliated with 8BitDo.*
