# WorkTracker and Invoicer

Tracks your billable time against clients and tasks, and turns it into GST invoices you can save as PDF, print or email.

**Version 1.3.3**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-worktracker-invoicer.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [WorkTrackerAndInvoicer_1.3.3.apk](https://github.com/Geffish/brainstrust-releases/releases/download/worktracker-and-invoicer-v1.3.3/WorkTrackerAndInvoicer_1.3.3.apk) | 27.4 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [WorkTrackerAndInvoicer_1.3.3_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/worktracker-and-invoicer-v1.3.3/WorkTrackerAndInvoicer_1.3.3_web.zip) | 1.0 MB | The web app, for hosting on your own web server. |
| Windows portable | [WorkTrackerAndInvoicer_1.3.3_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/worktracker-and-invoicer-v1.3.3/WorkTrackerAndInvoicer_1.3.3_x64.portable.exe) | 5.4 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [WorkTrackerAndInvoicer_1.3.3_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/worktracker-and-invoicer-v1.3.3/WorkTrackerAndInvoicer_1.3.3_x64.setup.msi) | 4.1 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged worktracker-and-invoicer-v…](https://github.com/Geffish/brainstrust-releases/releases?q=worktracker-and-invoicer-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed. Cancelling a file picker did the same.
- Settings: clicks on fields beside the **Save settings** button reach the field. An invisible strip covered them.

#### Security

- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
