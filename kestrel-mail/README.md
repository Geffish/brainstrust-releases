# Kestrel Mail

Kestrel Mail - secure email, news, feeds, calendar and contacts (Tauri)

**Version 0.4.1**, released 30/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [KestrelMail_0.4.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/kestrel-mail-v0.4.1/KestrelMail_0.4.1.apk) | 87.1 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [KestrelMail_0.4.1_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/kestrel-mail-v0.4.1/KestrelMail_0.4.1_web.zip) | 8.0 MB | The web app, for hosting on your own web server. |
| Windows portable | [KestrelMail_0.4.1_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/kestrel-mail-v0.4.1/KestrelMail_0.4.1_x64.portable.exe) | 29.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [KestrelMail_0.4.1_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/kestrel-mail-v0.4.1/KestrelMail_0.4.1_x64.setup.msi) | 11.2 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged kestrel-mail-v…](https://github.com/Geffish/brainstrust-releases/releases?q=kestrel-mail-v&expanded=true)

## What's new

#### Fixed
- **The Windows installer for 0.4.0 installed FontVault, another BrainsTrust app, instead of Kestrel Mail.** That installer has been withdrawn. If you ran it, uninstall FontVault if you don't want it, then install Kestrel Mail 0.4.1. Installed copies of Kestrel Mail refuse that file as an update, because it isn't signed with Kestrel's key. The portable, Android and web editions of 0.4.0 weren't affected.
- Android: Kestrel Mail could stop opening after its first launch, when the background mail check started at the same moment as the app. Opening 0.4.1 repairs affected installations and keeps their data.

#### Security
- Updated DOMPurify, which cleans the HTML in messages before they are shown, to a version without a known vulnerability.
- Updated the library that sends mail (lettre) to a version without known vulnerabilities, including one that could allow extra commands to be sent to the mail server.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
