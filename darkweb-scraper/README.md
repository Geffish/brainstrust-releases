# Dark Web Intelligence Scraper



**Version 2.1.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [DarkWebIntelligenceScraper_2.1.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/darkweb-scraper-v2.1.0/DarkWebIntelligenceScraper_2.1.0.apk) | 33.3 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [DarkWebIntelligenceScraper_2.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/darkweb-scraper-v2.1.0/DarkWebIntelligenceScraper_2.1.0_x64.setup.msi) | 5.0 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged darkweb-scraper-v…](https://github.com/Geffish/brainstrust-releases/releases?q=darkweb-scraper-v&expanded=true)

## What's new

#### Added
- Evidence: each matching page is saved exactly as received, with a JSON record of URL, title, matched terms, time found (UTC) and SHA-256 hash, in the app's data folder. Open folder / Delete all evidence under the status line. Only text and HTML pages, at most 10 MB each.
- Scheduled scans: repeat the scan every 1, 3, 6, 12 or 24 hours while the app is open. Pages that match a term for the first time get a "New" badge; scheduled scans that find new matches show a system notification.
- Data handling dialog listing what stays on the device and what is sent where, with Forget known matches.
- Update checks (asked once): signed in-app updates on Windows, a notice with the download page on Android.

#### Changed
- First-start agreement 1.1 spells out the authorised-use rules and data handling (asked again once).
- Results show when each page was found; exports include `found_at` and `evidence`.
- Downloads moved to https://github.com/Geffish/brainstrust-releases/tree/main/darkweb-scraper.
- Privacy Policy 1.1.
- Footer shows the real version (it said 2.0.0).

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
