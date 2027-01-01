# NAS Storage Access

Opens older network drives such as the Seagate GoFlex Home that only speak SMB1, without Flash and without turning SMB1 back on in Windows: browse, download, upload, rename, delete and open files.

**Version 1.4.1**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-nas-storage-access.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [NASStorageAccess_1.4.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.4.1/NASStorageAccess_1.4.1.apk) | 22.1 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows portable | [NASStorageAccess_1.4.1_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.4.1/NASStorageAccess_1.4.1_x64.portable.exe) | 4.1 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [NASStorageAccess_1.4.1_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.4.1/NASStorageAccess_1.4.1_x64.setup.msi) | 3.1 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged nas-storage-access-v…](https://github.com/Geffish/brainstrust-releases/releases?q=nas-storage-access-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed. Cancelling a file picker did the same.

#### Security

- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
