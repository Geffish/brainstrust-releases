# NAS Storage Access

Opens older network drives such as the Seagate GoFlex Home that only speak SMB1, without Flash and without turning SMB1 back on in Windows: browse, download, upload, rename, delete and open files.

**Version 1.4.0**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-nas-storage-access.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [NASStorageAccess_1.4.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.4.0/NASStorageAccess_1.4.0.apk) | 21.9 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows portable | [NASStorageAccess_1.4.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.4.0/NASStorageAccess_1.4.0_x64.portable.exe) | 4.1 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [NASStorageAccess_1.4.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/nas-storage-access-v1.4.0/NASStorageAccess_1.4.0_x64.setup.msi) | 3.0 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged nas-storage-access-v…](https://github.com/Geffish/brainstrust-releases/releases?q=nas-storage-access-v&expanded=true)

## What's new

#### Added

- **This PC beside the drive (Windows):** your own folders on the left, the drive on the right, as in FileZilla. Drag a file by its name from one side to the other to copy it, or use Cut, Copy and Paste. **Show this PC** hides or shows that side. In a narrow window, tabs switch between the two.
- **Cut, copy and paste** files and folders within the drive, between its shares, and between the drive and this PC: buttons, a right-click menu (a long press on Android), and Ctrl+X, Ctrl+C and Ctrl+V. Moving within a share is almost instant.
- **Subfolders** lists every file in a folder and all the folders below it, with a Folder column. It fills in as it searches, and you can stop it.
- **Type filter:** show only pictures, videos, music, documents or archives, or type your own endings, such as `jpg, png`.
- **Keep both** when a name is already there: the new copy is named "photo (2).jpg".
- Open, rename, delete (to the Recycle Bin) and make folders on this PC.

#### Changed

- Uploads keep each file's modified date, when the drive allows it.
- When you choose Replace, the old file is only replaced once the new copy is complete. Cancelling leaves the old file as it was.
- The file list scrolls inside the window, so the buttons stay in view.
- Removed the template notice from the legal documents.

#### Fixed

- Android: uploading a file to the drive works. Before, it stopped with "expected the file's bytes".

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
