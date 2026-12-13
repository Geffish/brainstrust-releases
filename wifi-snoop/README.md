# WiFi Snoop

Scans nearby WiFi networks and inspects the network you are on: signal and channel maps, saved passwords for this PC, and connected devices.

**Version 0.2.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-wifi-snoop.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [WiFiSnoop_0.2.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/wifi-snoop-v0.2.0/WiFiSnoop_0.2.0_x64.portable.exe) | 3.7 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [WiFiSnoop_0.2.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/wifi-snoop-v0.2.0/WiFiSnoop_0.2.0_x64.setup.msi) | 3.7 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged wifi-snoop-v…](https://github.com/Geffish/brainstrust-releases/releases?q=wifi-snoop-v&expanded=true)

## What's new

#### Added

- **Channel charts** for 2.4, 5 and 6 GHz, with your channel highlighted and the least crowded of channels 1, 6 and 11 suggested.
- A **signal-over-time** line for the network you're connected to.
- **Scan again** automatically every 15, 30 or 60 seconds; networks new since the last scan are marked, and gone ones counted.
- **Export** nearby networks or devices to CSV or JSON.
- **Known devices:** mark your own devices (with a name), and any you haven't marked are flagged.

#### Changed

- Revealing a saved password asks for confirmation the first time, and a revealed password hides again after 30 seconds.
- Updates and downloads now come from the public BrainsTrust releases page on GitHub.
- If the app's website can't be reached, update checks use the public BrainsTrust releases page on GitHub instead.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
