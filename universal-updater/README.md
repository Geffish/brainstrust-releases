# Universal Updater

Checks every package manager on your PC for updates in one place (winget, Microsoft Store, Chocolatey, Scoop, pip and npm, plus Windows Update), shows what would change, and updates what you choose with the output live on screen.

**Version 1.2.2**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-universal-updater.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [UniversalUpdater_1.2.2_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/universal-updater-v1.2.2/UniversalUpdater_1.2.2_x64.portable.exe) | 3.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [UniversalUpdater_1.2.2_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/universal-updater-v1.2.2/UniversalUpdater_1.2.2_x64.setup.msi) | 2.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged universal-updater-v…](https://github.com/Geffish/brainstrust-releases/releases?q=universal-updater-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed. Cancelling a file picker did the same.

#### Security

- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
