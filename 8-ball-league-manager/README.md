# 8-Ball League Manager



**Version 0.2.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [8BallLeagueManager_0.2.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/8-ball-league-manager-v0.2.0/8BallLeagueManager_0.2.0.apk) | 41.4 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [8BallLeagueManager_0.2.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/8-ball-league-manager-v0.2.0/8BallLeagueManager_0.2.0_x64.setup.msi) | 6.5 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged 8-ball-league-manager-v…](https://github.com/Geffish/brainstrust-releases/releases?q=8-ball-league-manager-v&expanded=true)

## What's new

#### Added

- Offline banner: says when the device has lost its connection (scores and changes are kept and sent when it comes back, while the app stays open) and when it's back online.
- Updates for the installed apps: the Windows app checks the signed release feed at start-up and every 6 hours and installs a new version when you agree; the Android app tells you and opens the download page. Asked once; change it in About → Updates.

#### Security

- Database rules: a league's venues, teams, players, officials, competitions, documents, match report templates and matches can be read only by that league's members and share-link viewers (and app managers). Before, any signed-in account, including an anonymous one, could read them. All 288 rules tests pass.

#### Changed

- Privacy Policy 1.1.
- README: offline behaviour, updates, the security rules and Firebase costs.

#### Not done

- Push notifications for fixtures and posted results: they need Firebase Cloud Messaging set up for Android and the Windows app (a native plugin and server keys). The in-app notification bell already shows them while the app is open.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
