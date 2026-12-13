# BrainsTrust Media Player

Cross-platform multimedia player, image viewer and file converter built with Tauri.

**Version 1.1.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [BrainsTrustMediaPlayer_1.1.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/brainstrust-media-player-v1.1.0/BrainsTrustMediaPlayer_1.1.0.apk) | 60.7 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [BrainsTrustMediaPlayer_1.1.0_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/brainstrust-media-player-v1.1.0/BrainsTrustMediaPlayer_1.1.0_web.zip) | 11.7 MB | The web app, for hosting on your own web server. |
| Windows portable | [BrainsTrustMediaPlayer_1.1.0_x64.portable.zip](https://github.com/Geffish/brainstrust-releases/releases/download/brainstrust-media-player-v1.1.0/BrainsTrustMediaPlayer_1.1.0_x64.portable.zip) | 12.0 MB | Unzip it anywhere (a folder or USB stick) and run the app inside. Keeps its data in a data folder beside it. |
| Windows installer | [BrainsTrustMediaPlayer_1.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/brainstrust-media-player-v1.1.0/BrainsTrustMediaPlayer_1.1.0_x64.setup.msi) | 13.2 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged brainstrust-media-player-v…](https://github.com/Geffish/brainstrust-releases/releases?q=brainstrust-media-player-v&expanded=true)

## What's new

The first stable release of BrainsTrust Media Player. It includes everything from the 1.1.0 betas: network playback (internet addresses and HLS streams), media servers (DLNA) and casting, Settings, Help, What's new and signed updates.

#### Changed
- **Updates and downloads now come from the public BrainsTrust releases page** (https://github.com/Geffish/brainstrust-releases/tree/main/brainstrust-media-player). The betas looked for updates in a private place they couldn't reach, so **if you have a 1.1.0 beta, download and install 1.1.0 once by hand**; later updates install themselves.
- **Report a problem** opens an issue on the BrainsTrust releases page.

#### Added
- **Converter: bitrate, image resolution and a 30-second sample.** The converter now lets you set the **Video bitrate** and **Audio bitrate** (Auto, or a fixed rate) instead of only the quality preset, choose an **Image resolution** by pixel size or percentage, and click **Export 30-second sample** to convert just a short clip so you can check the settings before converting the whole file.
- **Auto-hiding playlist and control bar.** While a video or song plays, both float over the viewer and fade away. Move the mouse to the left edge for the playlist, or near the bottom for the control bar; each stays while the mouse is over it and fades 2 seconds after it leaves. The control bar stays while paused. Full screen works the same way, and the playlist can now be shown there too. On touch screens a tap shows both for 4 seconds without pausing.
- **Video visualisers that never cover the picture.** Choose one from the Visualiser button while a video plays; it is drawn only in the black bars around the picture. Off by default.
- **Settings → Appearance → Effects transparency** sets how see-through the visualisers are.

#### Fixed
- Videos taller than the viewer's shape (for example 4:3 in a wide window) were cropped at the top and bottom instead of fitting with black bars at the sides.
- In full screen, clicking a control-bar button left the bar stuck on screen until you clicked elsewhere.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
