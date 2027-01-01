# Random Value Generator



**Version 0.3.1**, released 02/01/2027.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [RandomValueGenerator_0.3.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/random-value-generator-v0.3.1/RandomValueGenerator_0.3.1.apk) | 30.2 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [RandomValueGenerator_0.3.1_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/random-value-generator-v0.3.1/RandomValueGenerator_0.3.1_x64.setup.msi) | 5.5 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged random-value-generator-v…](https://github.com/Geffish/brainstrust-releases/releases?q=random-value-generator-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close when you press inside them and let go outside, as when selecting text.

#### Security

- The app can only read files you pick, no longer your whole user folder.
- The app's window now only loads content that comes with the app, so text from a file or the internet can't run as a program in it.
- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
