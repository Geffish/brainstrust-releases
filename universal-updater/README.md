# Universal Updater

Checks every package manager on your PC for updates in one place (winget, Microsoft Store, Chocolatey, Scoop, pip and npm, plus Windows Update), shows what would change, and updates what you choose with the output live on screen.

**Version 1.0.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-universal-updater.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [UniversalUpdater_1.0.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/universal-updater-v1.0.0/UniversalUpdater_1.0.0_x64.portable.exe) | 3.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [UniversalUpdater_1.0.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/universal-updater-v1.0.0/UniversalUpdater_1.0.0_x64.setup.msi) | 3.8 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged universal-updater-v…](https://github.com/Geffish/brainstrust-releases/releases?q=universal-updater-v&expanded=true)

## What's new

Universal Updater is now a Windows app, in place of the PowerShell script.

#### Added

- **One place for every package manager**: winget, Microsoft Store apps, Chocolatey, Scoop, pip (Python) and npm (Node.js) are found automatically, with a link to get the ones that aren't installed.
- **Check for updates** lists every available update with its installed and available versions, and changes nothing.
- **Update selected** updates only the packages you tick, one package manager at a time, with each tool's output live in the **Output log**. **Cancel** stops the tool that's running.
- **Windows Update**: lists the updates Windows is waiting to install, and opens Windows Update to install them.
- Administrator rights only when needed: the app runs as you, and Windows asks once when Chocolatey updates.
- Settings: check when the app starts, include winget packages with unknown versions, update Scoop's buckets before checking.
- The last check and the log are kept between runs; copy or save the log.
- Windows installer and portable app, with the BrainsTrust start-up screens, Help Guide, What's New, light and dark themes, and updates.

#### Removed

- Ninite: the script ran Ninite installers with a switch only Ninite Pro accepts.
- The script's restart-as-administrator button: the app asks only when a tool needs it.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
