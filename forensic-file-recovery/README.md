# Forensic File Recovery

Scans drives and disk images for deleted files and recovers them to another drive, without changing the drive it scans.

**Version 1.0.0**, released 02/01/2027.

Website, help guide and web app: <https://brainstrust-file-recovery.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [ForensicFileRecovery_1.0.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/forensic-file-recovery-v1.0.0/ForensicFileRecovery_1.0.0_x64.portable.exe) | 9.6 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [ForensicFileRecovery_1.0.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/forensic-file-recovery-v1.0.0/ForensicFileRecovery_1.0.0_x64.setup.msi) | 5.0 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged forensic-file-recovery-v…](https://github.com/Geffish/brainstrust-releases/releases?q=forensic-file-recovery-v&expanded=true)

## What's new

First release.

#### Added

- **Quick scan** reads a drive's own lists of files (NTFS, FAT12, FAT16, FAT32 and exFAT) and finds deleted files with their names, folders and dates.
- **Deep scan** also searches all the free space for more than 40 kinds of file by their contents, for when the lists are gone or the drive was formatted.
- Scan a drive letter, a whole disk or a disk image. The drive is only ever read, never changed.
- A map of the drive shows where deleted files turn up, with progress, speed and time left. Stop early and keep what's been found.
- Filter by name or folder, type, condition, size and date, and sort by any column, even with millions of files.
- Each file shows how likely it is to be complete, and why.
- Recover to another drive, with the original folders if you like. Saving to the scanned drive is refused, and nothing is ever replaced.
- A recovery report (CSV) with each file's original place and SHA-256 checksum.
- Windows installer, and a portable EXE that runs from a USB stick.
- A searchable Help Guide (press **F1**), light and dark themes, update checks if you want them, and backup and restore of your settings.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
