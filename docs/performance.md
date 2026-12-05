# Resource usage in v1.1.0

These are measurements of the public Preview Lite executable on Windows 11 x64 with a Ryzen 7 5700G, 16 logical processors and the .NET 10 Desktop Runtime. The tray ran offline in two independent 40-second windows after startup. The Battery page used a read-only 2.4 GHz connection for one 65-second window when available. CPU is the average process CPU during each window. Memory is sampled every five seconds. Table values are medians with min–max ranges.

| Workload | CPU, whole machine (%) | CPU, one logical core (%) | Private Bytes (MB) | Working Set (MB) |
| --- | ---: | ---: | ---: | ---: |
| Offline tray, window closed | 0.017 (0.012–0.022) | 0.273 (0.195–0.351) | 21.8 (21.6–22.0) | 78.2 (78.0–78.3) |
| Connected Battery page | 0.128 (0.128–0.128) | 2.043 (2.043–2.043) | 89.3 (86.8–95.0) | 153.4 (151.7–160.3) |

Private Bytes is memory committed privately to the process. Working Set is the resident memory Windows reports for the process, including shared pages. Device polling, open pages and Windows configuration can change both measures.

The Lite and Portable packages each opened and closed the tray and all eight app pages with zero device commands in offline smoke tests.
