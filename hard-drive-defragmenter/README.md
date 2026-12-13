# Hard Drive Defragmenter



**Version 0.2.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [HardDriveDefragmenter_0.2.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/hard-drive-defragmenter-v0.2.0/HardDriveDefragmenter_0.2.0.apk) | 24.0 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [HardDriveDefragmenter_0.2.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/hard-drive-defragmenter-v0.2.0/HardDriveDefragmenter_0.2.0_x64.setup.msi) | 6.0 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged hard-drive-defragmenter-v…](https://github.com/Geffish/brainstrust-releases/releases?q=hard-drive-defragmenter-v&expanded=true)

## What's new

#### Added
- Update checks: the app asks once whether to check for updates at start-up, and installs signed updates from the BrainsTrust releases repository only when you choose to. Settings › Updates has **Check now** and an on/off switch.

#### Changed
- Windows-only: the Android edition is withdrawn. Android cannot defragment or TRIM drives, so it offered only the interface and an app-cache cleaner. The web edition stays.
- Downloads now come from https://github.com/Geffish/brainstrust-releases/tree/main/hard-drive-defragmenter.
- Privacy Policy updated to describe the update check.

#### Notes
- Scheduled maintenance (suggested in the apps report) was already available in Settings › Scheduled maintenance.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
