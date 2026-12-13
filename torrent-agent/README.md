# Torrent Agent

Downloads and manages torrents and magnet links, with built-in search, RSS automatic downloads and a speed schedule. Windows desktop app, portable app and a headless server with a web interface.

**Version 0.6.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows program | [TorrentAgentServer_0.6.0_x64.exe](https://github.com/Geffish/brainstrust-releases/releases/download/torrent-agent-v0.6.0/TorrentAgentServer_0.6.0_x64.exe) | 17.9 MB | Runs without installing. |
| Windows portable | [TorrentAgent_0.6.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/torrent-agent-v0.6.0/TorrentAgent_0.6.0_x64.portable.exe) | 29.3 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [TorrentAgent_0.6.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/torrent-agent-v0.6.0/TorrentAgent_0.6.0_x64.setup.msi) | 12.4 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged torrent-agent-v…](https://github.com/Geffish/brainstrust-releases/releases?q=torrent-agent-v&expanded=true)

## What's new

#### Added

- **RSS feeds with automatic downloads:** add a site's RSS feed under **RSS**, then rules that say what to download (words a title must have, words it mustn't, either-or words and phrases). Each rule can be limited to one feed, choose a category and add paused. Feeds are checked every 30 minutes (you can change this) or on demand; the item list shows which rule matches each item, and any item can be downloaded by hand. Works in the desktop app, the web app and the server.
- **Speed schedule:** different download and upload limits at set times on chosen days, such as full speed overnight. The status bar shows when the schedule's limits apply.
- **Watch while downloading:** a file's **download in order** button (Files tab) makes it download from start to end, so a video can be played in a player while the rest arrives.

#### Changed

- **The standalone server needs a password by default.** The first time it starts it creates one and prints it once; change it with `--set-password`, or start it with `--no-password` to use it on this PC only without one.
- Updates and downloads now come from the public BrainsTrust releases page on GitHub ([Geffish/brainstrust-releases](https://github.com/Geffish/brainstrust-releases/tree/main/torrent-agent)). The old feed pointed at a private repository, so copies of 0.5.0 and earlier can't see this update: install 0.6.0 once by hand and later updates arrive automatically.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
