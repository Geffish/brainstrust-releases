# Steganography

Hides a text file inside a picture, encrypted with a password, and gets it back out.

**Version 1.2.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-steganography.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [Steganography_1.2.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/steganography-v1.2.0/Steganography_1.2.0.apk) | 20.1 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [Steganography_1.2.0_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/steganography-v1.2.0/Steganography_1.2.0_web.zip) | 0.3 MB | The web app, for hosting on your own web server. |
| Windows portable | [Steganography_1.2.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/steganography-v1.2.0/Steganography_1.2.0_x64.portable.exe) | 3.7 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [Steganography_1.2.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/steganography-v1.2.0/Steganography_1.2.0_x64.setup.msi) | 3.7 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged steganography-v…](https://github.com/Geffish/brainstrust-releases/releases?q=steganography-v&expanded=true)

## What's new

#### Added

- **AES-256-GCM**, now the default for new pictures. It detects a wrong password or a changed picture every time, and its key comes from your password through 600,000 rounds of PBKDF2 with a random salt, so short passwords are far harder to guess. Pictures from earlier versions still open as before.
- **Type or paste** the text to hide, instead of choosing a file.
- Revealed text now **shows on screen**, with **Copy** and **Save as a file…** buttons.

#### Changed

- AES-256-CBC and Fernet are now marked as the methods to use only when a picture must open in version 1.0.
- Downloads and updates now come from the public BrainsTrust releases page on GitHub, so update checks work again.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
