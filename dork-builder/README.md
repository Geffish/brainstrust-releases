# Dork Builder

Builds advanced search queries that show what a website exposes by mistake, for checking sites you're responsible for.

**Version 1.1.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-dork-builder.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [DorkBuilder_1.1.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/dork-builder-v1.1.0/DorkBuilder_1.1.0.apk) | 20.1 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [DorkBuilder_1.1.0_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/dork-builder-v1.1.0/DorkBuilder_1.1.0_web.zip) | 0.3 MB | The web app, for hosting on your own web server. |
| Windows portable | [DorkBuilder_1.1.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/dork-builder-v1.1.0/DorkBuilder_1.1.0_x64.portable.exe) | 3.7 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [DorkBuilder_1.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/dork-builder-v1.1.0/DorkBuilder_1.1.0_x64.setup.msi) | 3.7 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged dork-builder-v…](https://github.com/Geffish/brainstrust-releases/releases?q=dork-builder-v&expanded=true)

## What's new

#### Added

- **Checklist** view: every template for one site in one list. Run each search, record whether it found something, add notes, and export the results as a CSV report. Results are kept for each domain.
- **Bing and DuckDuckGo**, as well as Google. Queries are adjusted where the engines' operators differ, with a note when a search may find less.
- **My templates**: save your own queries as templates, with the target domain turned into `{target}` so they work for any site.

#### Changed

- Downloads and updates now come from the public BrainsTrust releases page on GitHub, so update checks work again.

#### Security

- Updated serde_json to 1.0.157 (RUSTSEC-2026-0649, -0650, -0659).

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
