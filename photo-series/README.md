# Photo Series



**Version 0.5.1**, released 01/01/2027.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [PhotoSeries_0.5.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/photo-series-v0.5.1/PhotoSeries_0.5.1.apk) | 124.5 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [PhotoSeries_0.5.1_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/photo-series-v0.5.1/PhotoSeries_0.5.1_x64.setup.msi) | 14.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged photo-series-v…](https://github.com/Geffish/brainstrust-releases/releases?q=photo-series-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed.
- The agreement screen showed as plain, unstyled text, because the app's own security rules blocked its styling. It looks right again.

#### Security

- The self-hosted server no longer answers other websites. Before this, any website open in a browser on the same computer could read its photos. It also needs a password before it will listen beyond that computer.
- The saved Claude API key is now encrypted by Windows for your account. A key saved by an earlier version is encrypted the first time this version starts.
- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
