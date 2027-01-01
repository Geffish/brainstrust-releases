# Shot Clock

A shot clock and two-player scoreboard for pool competitions.

**Version 1.4.2**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-shot-clock.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [ShotClock_1.4.2.apk](https://github.com/Geffish/brainstrust-releases/releases/download/shot-clock-v1.4.2/ShotClock_1.4.2.apk) | 20.6 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [ShotClock_1.4.2_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/shot-clock-v1.4.2/ShotClock_1.4.2_web.zip) | 0.4 MB | The web app, for hosting on your own web server. |
| Windows portable | [ShotClock_1.4.2_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/shot-clock-v1.4.2/ShotClock_1.4.2_x64.portable.exe) | 3.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [ShotClock_1.4.2_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/shot-clock-v1.4.2/ShotClock_1.4.2_x64.setup.msi) | 3.0 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged shot-clock-v…](https://github.com/Geffish/brainstrust-releases/releases?q=shot-clock-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed. Cancelling a file picker did the same.

#### Security

- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
