# WorkTracker and Invoicer

Tracks your billable time against clients and tasks, and turns it into GST invoices you can save as PDF, print or email.

**Version 1.1.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-worktracker-invoicer.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [WorkTrackerAndInvoicer_1.1.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/worktracker-and-invoicer-v1.1.0/WorkTrackerAndInvoicer_1.1.0.apk) | 27.0 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [WorkTrackerAndInvoicer_1.1.0_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/worktracker-and-invoicer-v1.1.0/WorkTrackerAndInvoicer_1.1.0_web.zip) | 0.9 MB | The web app, for hosting on your own web server. |
| Windows portable | [WorkTrackerAndInvoicer_1.1.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/worktracker-and-invoicer-v1.1.0/WorkTrackerAndInvoicer_1.1.0_x64.portable.exe) | 5.3 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [WorkTrackerAndInvoicer_1.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/worktracker-and-invoicer-v1.1.0/WorkTrackerAndInvoicer_1.1.0_x64.setup.msi) | 4.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged worktracker-and-invoicer-v…](https://github.com/Geffish/brainstrust-releases/releases?q=worktracker-and-invoicer-v&expanded=true)

## What's new

#### Added

- **Getting paid:** record the date an invoice was paid (its sessions are marked paid too), filter invoices by **Unpaid**, **Overdue** or **Paid**, and see how much you're owed and how many days each invoice is overdue.
- **Payment reminders:** **Send reminder** emails the client a polite reminder with the invoice attached, from the invoice's menu or the new overdue list on the Dashboard. The invoice shows when the last reminder was sent.
- **Tags on sessions:** choose tags in the session editor, see them on each session, and filter Sessions by tag.
- **Billing increment per task:** an hourly task can have its own block length, used when you choose it.
- **Export settings** now includes your business details and billing defaults.

#### Changed

- Updates and downloads now come from the public BrainsTrust releases page on GitHub, and update checks use it when the app's website can't be reached.
- The database moves to version 7 (three new columns). A copy is kept before the upgrade; version 1.0.0 can't open the upgraded database.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
