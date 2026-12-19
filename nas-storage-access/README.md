# NAS Storage Access

Opens older network drives such as the Seagate GoFlex Home that only speak SMB1, without Flash and without turning SMB1 back on in Windows: browse, download, upload, rename, delete and open files.

**Version 1.1.0**, released 19/12/2026.

Website, help guide and web app: <https://brainstrust-nas-storage-access.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [NASStorageAccess_1.1.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.1.0/NASStorageAccess_1.1.0.apk) | 21.6 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows portable | [NASStorageAccess_1.1.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.1.0/NASStorageAccess_1.1.0_x64.portable.exe) | 4.0 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [NASStorageAccess_1.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.1.0/NASStorageAccess_1.1.0_x64.setup.msi) | 3.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged nas-storage-access-v…](https://github.com/Geffish/brainstrust-releases/releases?q=nas-storage-access-v&expanded=true)

## What's new

#### Added

- **Find drives on your network:** choose Find beside the address box to search your local network. Each device that shares files is listed with its name and whether this app can open it (SMB1). Choose one to fill in its address. VPN and mobile-data links are skipped.
- **Saved drives:** every drive you connect to is kept in a list with its name, address, user name and the share and folder you were in. Choose one to fill in the form, then type the password. Rename or remove drives from the list. The password is still never saved.

#### Changed

- The address and user name remembered by version 1.0 become your first saved drive.
- Settings → Drive: "Save drives I connect to" replaces "Remember the address and user name", and Forget all clears the saved drives.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
