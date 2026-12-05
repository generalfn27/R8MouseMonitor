# PC Resource Usage (v1.1.0)

R8 Mouse Monitor is built to sit quietly in your Windows taskbar without slowing down your PC or games.

## Summary

- **Sitting in the taskbar (window closed):** ~**0.02% CPU** (`0.017%` median) and **21.8 MB** private memory (**78.2 MB** total including shared Windows/.NET files).
- **Window open on the Battery page (2.4 GHz):** ~**0.13% CPU** (`0.128%`) and **89.3 MB** private memory (**153.4 MB** total).

## Test Results (v1.1.0 Lite)

Measured on Windows 11 x64 (Ryzen 7 5700G, 16 logical processors, .NET 10 Desktop Runtime). Values show the median with the min–max range in parentheses.

| What the app was doing | CPU Usage (whole PC) | Memory (Private) | Memory (Total / Working Set) |
| --- | ---: | ---: | ---: |
| Running in the taskbar (window closed) | 0.017% (0.012–0.022%) | 21.8 MB (21.6–22.0 MB) | 78.2 MB (78.0–78.3 MB) |
| Window open on Battery page (2.4 GHz) | 0.128% | 89.3 MB (86.8–95.0 MB) | 153.4 MB (151.7–160.3 MB) |

*Note: **Private memory** (Private Bytes) is the memory used exclusively by the app. **Total memory** (Working Set) also counts shared Windows and .NET libraries already loaded in RAM. Actual numbers vary slightly with mouse polling rate, open tabs, and Windows setup.*

[Back to README](../README.md)
