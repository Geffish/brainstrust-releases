# Network Tools

Finds the devices on your network, checks them for risky services, and shows what this device has open and plugged in.

**Version 1.0.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-network-tools.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [NetworkTools_1.0.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/network-tools-v1.0.0/NetworkTools_1.0.0.apk) | 36.5 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [NetworkTools_1.0.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/network-tools-v1.0.0/NetworkTools_1.0.0_x64.setup.msi) | 5.0 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged network-tools-v…](https://github.com/Geffish/brainstrust-releases/releases?q=network-tools-v&expanded=true)

## What's new

First release. Network Tools replaces four apps: NetScope, Network Discovery, Self Port Scanner and Fingerprint Collector.

#### Added

- **Network:** finds every device on the ranges you choose (ARP, ping, TCP, neighbour cache, mDNS and SSDP), with its name, maker, type and open services. Device details have quick actions: open its web page or shared folders, connect with Remote Desktop, wake it with Wake-on-LAN, or check it again.
- **Your devices:** name your devices, mark them as known, and see which are new or missing since the last scan. The last 100 scans are kept.
- **Map:** a map of the last scan, with the router in the middle and devices grouped around it by type.
- **Security:** risky and out-of-date services explained in plain English, and an optional default password check for one device at a time (private addresses only, after you confirm).
- **This device:** its fingerprint history, network interfaces and Wi-Fi, its listening ports with the program that owns each, and a check of any port range.
- **Attached:** USB devices, drives, printers, monitors and other plugged-in devices.
- **Reports:** a full report as HTML (print it to PDF), JSON, CSV or text.
- Automatic scans every 15 minutes to once a day while the app is open, with notifications for new and missing devices.
- Import your history from Fingerprint Collector (This device → History → Import CSV).
- Help Guide, themes, settings backup, update checks and Report a problem.

#### Changed from the old apps

- One scanner instead of three: Fingerprint Collector's, which finds and identifies the most devices.
- No system-tray mode or start at sign-in in this version. Automatic scans run while the app is open.
- No web version: a browser can't scan a network.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
