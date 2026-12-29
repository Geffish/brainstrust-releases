# WiFi Snoop

Scans nearby WiFi networks and inspects the network you are on: signal and channel maps, saved passwords for this PC, and connected devices.

**Version 0.3.0**, released 29/12/2026.

Website, help guide and web app: <https://brainstrust-wifi-snoop.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [WiFiSnoop_0.3.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/wifi-snoop-v0.3.0/WiFiSnoop_0.3.0_x64.portable.exe) | 3.7 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [WiFiSnoop_0.3.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/wifi-snoop-v0.3.0/WiFiSnoop_0.3.0_x64.setup.msi) | 2.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged wifi-snoop-v…](https://github.com/Geffish/brainstrust-releases/releases?q=wifi-snoop-v&expanded=true)

## What's new

#### Added

- **Security grading:** each nearby network, and the one you're connected to, now shows its security as a plain protocol badge — Open, WEP, WPA, WPA2 or WPA3 (with "Enterprise" and the cipher, e.g. AES-CCMP) — colour-coded by how safe it is. Open, WEP and legacy WPA/TKIP networks are flagged with a hover note explaining the risk.

#### Changed

- Every screen now scrolls to content below or beside the window, by mouse wheel (Shift + wheel sideways), touchpad, swipe or keyboard, not only with Tab. Scroll bars are hidden unless a list or log needs one.
- Settings → General: theme, region, updates and your data are now collapsible sections. They start closed, and opening one closes the others.

#### Security

- Updated or replaced third-party components with known vulnerabilities.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
