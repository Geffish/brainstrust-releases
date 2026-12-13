# BitTorrent Search Engine



**Version 2.1.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows installer | [BitTorrentSearchEngine_2.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/bittorrent-search-engine-v2.1.0/BitTorrentSearchEngine_2.1.0_x64.setup.msi) | 6.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged bittorrent-search-engine-v…](https://github.com/Geffish/brainstrust-releases/releases?q=bittorrent-search-engine-v&expanded=true)

## What's new

#### Added
- **Automatic updates.** The app checks for a new version at start-up and every 6 hours, shows what's new, and installs the signed update with **Install and restart**. Turn it off, choose the Beta channel or check now in Settings → Updates. Downloads: https://github.com/Geffish/brainstrust-releases/tree/main/bittorrent-search-engine
- **Search filters:** size, file type, when a torrent was first seen and how many files it has.
- **Open in Torrent Agent:** send a result's magnet link straight to Torrent Agent.
- **Crawler limits:** a disk-space cap for the index, and how many torrent details are downloaded at once (less bandwidth and processor time). The status bar shows how much space the index takes.
- **Blocked words:** torrents whose name contains one are never indexed, and **Remove matching torrents from the index** deletes ones already there.

#### Changed
- The Privacy Policy (version 1.2) describes the update check.
- 2.0.0 had no updater, so install 2.1.0 once by hand from the download page; later versions install themselves.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
