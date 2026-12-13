# Debloater for Windows

Cleans up a Windows PC: removes trialware and unwanted preinstalled apps, reviews privacy settings, and turns off unneeded startup items and services.

**Version 1.1.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-debloater.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [DebloaterForWindows_1.1.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/debloater-for-windows-v1.1.0/DebloaterForWindows_1.1.0_x64.portable.exe) | 4.0 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [DebloaterForWindows_1.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/debloater-for-windows-v1.1.0/DebloaterForWindows_1.1.0_x64.setup.msi) | 3.8 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged debloater-for-windows-v…](https://github.com/Geffish/brainstrust-releases/releases?q=debloater-for-windows-v&expanded=true)

## What's new

#### Added

- **Scheduled tasks** that collect data or show suggestions (12 from Windows and Office, such as the Customer Experience Improvement Program and the Office telemetry agent) can be turned off, and on again.
- **Turn on again** for services: a service comes back with the start type it had before Debloater turned it off.
- **Save choices** and **Load choices** on the Dashboard, to tick the same items on several PCs.
- A **System Restore point** is made before the first change each time you open the app (Settings › Restore point before changes).

#### Changed

- Updates and downloads now come from the public BrainsTrust releases page on GitHub.
- If the app's website can't be reached, update checks use the public BrainsTrust releases page on GitHub instead.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
