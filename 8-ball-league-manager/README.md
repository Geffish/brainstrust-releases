# 8-Ball League Manager



**Version 0.3.1**, released 02/01/2027.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [8BallLeagueManager_0.3.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/8-ball-league-manager-v0.3.1/8BallLeagueManager_0.3.1.apk) | 28.9 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [8BallLeagueManager_0.3.1_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/8-ball-league-manager-v0.3.1/8BallLeagueManager_0.3.1_x64.setup.msi) | 5.8 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged 8-ball-league-manager-v…](https://github.com/Geffish/brainstrust-releases/releases?q=8-ball-league-manager-v&expanded=true)

## What's new

#### Fixed

- The question about checking for updates at start-up showed without its styling, so it was easy to miss. It now appears as a box again.
- Boxes no longer close when you press inside them and let go outside, as when selecting text.

#### Security

- Web app: other websites can no longer show it inside their own pages, where they could trick you into pressing its buttons.
- The app's window no longer runs scripts written inside its page, only the app's own files.
- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
