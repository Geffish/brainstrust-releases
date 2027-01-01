# Network Tools

Finds the devices on your network, checks them for risky services, and shows what this device has open and plugged in.

**Version 1.2.2**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-network-tools.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [NetworkTools_1.2.2.apk](https://github.com/Geffish/brainstrust-releases/releases/download/network-tools-v1.2.2/NetworkTools_1.2.2.apk) | 36.6 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [NetworkTools_1.2.2_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/network-tools-v1.2.2/NetworkTools_1.2.2_x64.setup.msi) | 4.2 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged network-tools-v…](https://github.com/Geffish/brainstrust-releases/releases?q=network-tools-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed. Cancelling a file picker did the same.

#### Security

- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
