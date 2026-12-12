# SecureWipe Pro

Overwrites a drive's free space so deleted files can't be recovered, without touching the files still on it.

**Version 1.1.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-securewipe-pro.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [SecureWipePro_1.1.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/securewipe-pro-v1.1.0/SecureWipePro_1.1.0_x64.portable.exe) | 3.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [SecureWipePro_1.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/securewipe-pro-v1.1.0/SecureWipePro_1.1.0_x64.setup.msi) | 3.8 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged securewipe-pro-v…](https://github.com/Geffish/brainstrust-releases/releases?q=securewipe-pro-v&expanded=true)

## What's new

#### Added

- **Check the last pass (verify):** reads everything the last pass wrote back from the drive, past Windows' cache, and checks it matches.
- **Clean the file table (NTFS):** overwrites the free entries in NTFS's file table, where very small deleted files can remain. Not on the Windows drive.
- **Secure Format:** erases a whole spare or removable drive with a Windows full format (NTFS, exFAT or FAT32). Asks for the drive letter and the word ERASE, and refuses the Windows drive, the drive the app runs from, and drives with Windows or a page file on them.
- Time estimates use the speed measured the last time each drive was wiped.
- Your verify and file-table choices are remembered.

#### Changed

- Updates now come from the public BrainsTrust releases page on GitHub, so update checks work for everyone.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
