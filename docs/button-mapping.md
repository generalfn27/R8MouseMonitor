# Button Mapping & DPI Switch Guide

You can remap the side buttons and wheel click on your 8BitDo Retro R8 Mouse right from the app.

## How to Remap a Button

1. Connect your mouse using the **USB-C cable** or the **2.4 GHz wireless dongle** *(button mapping is not available over Bluetooth)*.
2. Make sure **8BitDo Ultimate Software V2** is closed so the two apps don't conflict.
3. Open **Mouse → Button mapping** in R8 Mouse Monitor.
4. Wait a moment for your current button layout to load (or click **Read from mouse**).
5. Click a **side button** or **Wheel click**, pick the new action you want, and click **Apply to mouse**.

## Helpful Shortcuts

- **Reset to defaults:** Sets the side buttons back to standard Forward and Back (matching your left/right-handed setting), disables the opposite side, and sets the wheel back to Middle click. Click **Apply to mouse** to save.
- **Save a default profile:** Go to **Profiles → New default profile** to create a clean backup template with default button mappings and 6 DPI stages.
- **DPI button:** Clicking the **DPI switch** takes you straight to the DPI stage editor so you can customize the stages it cycles through. *(Left click, right click, and the DPI button's cycle behavior are protected so you don't accidentally lock yourself out.)*

## Troubleshooting

If button mapping temporarily pauses (for example, if the mouse didn't reply in time):
- Your battery reading and regular mouse settings will keep working normally.
- Simply **close and reopen R8 Mouse Monitor** to reconnect button mapping, and make sure 8BitDo Ultimate Software is closed.

<details>
<summary>Advanced: Exporting a diagnostic log for bug reports</summary>

If button mapping pauses repeatedly, close the app and launch it from PowerShell in your app folder with extra logging turned on:

```powershell
.\R8MouseMonitor.exe --diag-level 1
```

Reproduce the issue in **Mouse → Button mapping**, then go to **Diagnostics → Recovery & events** and click **Export** before restarting. You can attach that sanitized file to a GitHub Issue.

</details>

[Back to v1.1.0 Release Notes](releases/v1.1.0.md)
