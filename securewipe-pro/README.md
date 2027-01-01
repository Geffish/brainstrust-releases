# SecureWipe Pro

Overwrites a drive's free space so deleted files can't be recovered, without touching the files still on it.

**Version 1.3.2**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-disk-wiper.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [SecureWipePro_1.3.2_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/securewipe-pro-v1.3.2/SecureWipePro_1.3.2_x64.portable.exe) | 3.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [SecureWipePro_1.3.2_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/securewipe-pro-v1.3.2/SecureWipePro_1.3.2_x64.setup.msi) | 2.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged securewipe-pro-v…](https://github.com/Geffish/brainstrust-releases/releases?q=securewipe-pro-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed. Cancelling a file picker did the same.

#### Security

- Secure Format no longer runs its administrator step from a file in the temporary folder, which another program could have changed while Windows asked for permission.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
