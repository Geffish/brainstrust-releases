# Konnektor



**Version 1.1.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows installer | [Konnektor_1.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/konnektor-v1.1.0/Konnektor_1.1.0_x64.setup.msi) | 5.7 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged konnektor-v…](https://github.com/Geffish/brainstrust-releases/releases?q=konnektor-v&expanded=true)

## What's new

#### Added

- Clipboard sharing: Send clipboard and Get clipboard buttons on the viewing toolbar copy text either way.
- File transfer: Send file on the viewing toolbar saves a file (up to 4 GB) in Downloads\Konnektor on the host. Existing files are never overwritten.
- Host options: choose which screen to share on a computer with several monitors, pick a picture size, and allow or refuse clipboard and file requests.
- Automatic updates: Konnektor asks once whether to check for updates at start-up, checks every 6 hours, and installs a signed update and restarts when you agree. Updates come from the BrainsTrust releases feed on GitHub.
- Help: Host options, Updates and the new toolbar buttons.

#### Fixed

- The main screen now scrolls with the mouse wheel. Before, it only moved when you tabbed between fields.

#### Added

- Click an empty area of the main screen or Help and drag to scroll.
- The Session Code line is always shown in the Share box and says what it is waiting for, such as "Needs a Relay server".
- Help: a "Getting a Session Code" section.

#### Changed

- Konnektor opens maximised, with the Share and Connect boxes side by side, so every field fits on one screen without scrolling (checked at 1366 × 768 and 1920 × 1080).

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
