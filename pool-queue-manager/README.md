# Pool Queue Manager



**Version 1.2.1**, released 02/01/2027.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [PoolQueueManager_1.2.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/pool-queue-manager-v1.2.1/PoolQueueManager_1.2.1.apk) | 23.4 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [PoolQueueManager_1.2.1_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/pool-queue-manager-v1.2.1/PoolQueueManager_1.2.1_x64.setup.msi) | 3.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged pool-queue-manager-v…](https://github.com/Geffish/brainstrust-releases/releases?q=pool-queue-manager-v&expanded=true)

## What's new

#### Fixed

- The question about checking for updates at start-up showed without its styling, so it was easy to miss. It now appears as a box again.
- The countdown has its own colour for each table again.
- Adding a name: clicking again in the name field, or on the **+** button, no longer closes the keyboard and clears the name.

#### Security

- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
