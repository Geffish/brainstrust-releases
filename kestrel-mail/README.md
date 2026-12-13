# Kestrel Mail

Kestrel Mail - secure email, news, feeds, calendar and contacts (Tauri)

**Version 0.4.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [KestrelMail_0.4.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/kestrel-mail-v0.4.0/KestrelMail_0.4.0.apk) | 87.4 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [KestrelMail_0.4.0_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/kestrel-mail-v0.4.0/KestrelMail_0.4.0_web.zip) | 8.1 MB | The web app, for hosting on your own web server. |
| Windows portable | [KestrelMail_0.4.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/kestrel-mail-v0.4.0/KestrelMail_0.4.0_x64.portable.exe) | 30.1 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [KestrelMail_0.4.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/kestrel-mail-v0.4.0/KestrelMail_0.4.0_x64.setup.msi) | 5.0 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged kestrel-mail-v…](https://github.com/Geffish/brainstrust-releases/releases?q=kestrel-mail-v&expanded=true)

## What's new

#### Added
- **Undo send.** After you choose Send, a bar shows a countdown with **Undo** and **Send now**. Undo opens the message again so you can change it. Choose how long to wait (off, 5, 10, 20 or 30 seconds) in **Settings → Mail**. The message is saved as a draft while it waits.
- **Conversation view.** Tick **Conversations** above the message list to group replies with the message they answer. Each conversation shows its newest message and a count; open it to see the rest.

#### Changed
- Downloads and updates now come from the public BrainsTrust releases page (https://github.com/Geffish/brainstrust-releases/tree/main/kestrel-mail). **If you have version 0.3.0, download and install 0.4.0 once by hand**: the update check in 0.3.0 can't reach new versions. Later updates install themselves.
- Problem reports sent as a GitHub issue go to the BrainsTrust releases repository.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
