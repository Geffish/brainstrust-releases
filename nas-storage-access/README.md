# NAS Storage Access

Opens older network drives such as the Seagate GoFlex Home that only speak SMB1, without Flash and without turning SMB1 back on in Windows: browse, download, upload, rename, delete and open files.

**Version 1.0.0**, released 19/12/2026.

Website, help guide and web app: <https://brainstrust-nas-storage-access.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [NASStorageAccess_1.0.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.0.0/NASStorageAccess_1.0.0.apk) | 21.4 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows portable | [NASStorageAccess_1.0.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.0.0/NASStorageAccess_1.0.0_x64.portable.exe) | 3.9 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [NASStorageAccess_1.0.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.0.0/NASStorageAccess_1.0.0_x64.setup.msi) | 3.8 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged nas-storage-access-v…](https://github.com/Geffish/brainstrust-releases/releases?q=nas-storage-access-v&expanded=true)

## What's new

#### Added

- First release, replacing the GoFlex Browser script: opens older network drives that only speak SMB1, such as the Seagate GoFlex Home, without turning SMB1 back on in Windows.
- Connect with the drive's address, user name and password. The app tries port 445 and then port 139, with NTLMv2 and then NTLMv1, and explains what to check if none works. The password is never saved.
- Browse shares and folders, sort by name, size, date or type, and show or hide hidden files.
- Download files and folders (Android saves them to Download/NAS Storage Access), upload files and folders (drag and drop on Windows), make folders, rename and delete, and open a file in its usual app.
- Progress with Cancel for every copy and delete; nothing half-copied is left behind.
- Reconnects by itself when the drive drops an idle connection, and shows the drive's free space.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
