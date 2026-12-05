# Button mapping and the DPI switch

Open **Mouse → Button mapping** with the mouse on USB-C or its 2.4 GHz receiver. Close 8BitDo Ultimate Software so the monitor can obtain exclusive access. Wait for the current assignments or choose **Read from mouse**. Select a side button or **Wheel click**, choose an action, then select **Apply to mouse**. Check the verified assignment after the readback.

- **Reset to defaults** stages the handedness-appropriate Forward and Back buttons, disables the other side, and restores Middle click to the wheel. Apply writes the staged assignments.
- **Profiles → New default profile** saves a local right-handed template with the default mapping and a six-stage DPI table. Use the profile preview to review every setting before applying it.
- **DPI switch → Customize DPI stages** opens the enabled-stage and DPI value controls. The supported HID mapping records cover main clicks, the wheel click and four side buttons. The main clicks are protected and firmware 11.03 has no verified mapping record for the physical DPI switch. The documented switch action is to cycle DPI stages. [8BitDo manual](https://download.8bitdo.com/Manual/Other/8BitDo-Retro-R8-Mouse-Xbox-Edition.pdf#page=4)

Keep local-draft-only actions in a profile for review. Live assignment availability depends on the precise action, original assignment, firmware and transport.

## When mapping is suspended

A reply that fails correlation or an exchange that ends without a verified response suspends mapping for that transport in the current monitor process. Battery and ordinary settings can still be online. Restart the monitor to establish a fresh mapping session. Review any unresolved recovery warning before attempting another write.

If suspension repeats, close the monitor, then run the preview from its folder with detailed capture enabled for the session.

```powershell
.\R8MouseMonitor.exe --diag-level 1
```

Reproduce the issue in **Mouse → Button mapping**. In **Diagnostics → Recovery & events**, look for a `NativeMapping` event. Export the sanitized diagnostics before restarting. The capture-level control on the Diagnostics page applies while that page is active.

| Event | Meaning | Export values |
| --- | --- | --- |
| `ReplyMismatch` | A reply did not match the pending mapping exchange. | Expected selector or slot, observed selector or slot |
| `UnexpectedReply` | A mapping reply arrived without an eligible pending mapping exchange. | `-1`, observed selector or slot |
| `ExchangeIncomplete` | A dispatched exchange ended without a verified reply. | Requested selector or slot, numeric transport outcome |

[v1.1.0 release notes and checksums](releases/v1.1.0.md)
