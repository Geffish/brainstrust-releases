# Konnektor



**Version 1.2.0**, released 29/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows installer | [Konnektor_1.2.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/konnektor-v1.2.0/Konnektor_1.2.0_x64.setup.msi) | 4.8 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged konnektor-v…](https://github.com/Geffish/brainstrust-releases/releases?q=konnektor-v&expanded=true)

## What's new

#### Added

- Help is rewritten, with a topic list. New topics: selecting several files on the host, copying files between computers in each direction, copying text, the mouse and keyboard, and fixing problems.
- The Relay box can come pre-filled with a built-in relay address, so Session Codes work with no setup. It stays empty until a relay is running, and an address you type yourself always wins.
- The relay server now comes with Konnektor. Help → "Running your own relay server" has a Save relay server… button and step-by-step setup with a Copy button for each command. Konnektor never runs the relay itself.
- Links from the main screen to that Help section: under the Relay box, on the Session Code line, and when Start Hosting finds that people outside your network can't reach this PC.
- `relay-server/SETUP.md`: the same setup for developers, plus a rented Linux server.

#### Changed

- Every screen now scrolls to content below or beside the window, by mouse wheel (Shift + wheel sideways), touchpad, swipe or keyboard, not only with Tab. Scroll bars are hidden unless a list or log needs one.
- Click and drag any screen with the mouse to scroll it up, down, left or right when part of it is out of view. Buttons, fields, sliders and text selection work as before.
- The relay server (1.0.2) runs in the background with no console window on Windows.

#### Fixed

- Shift + click and Ctrl + click now work on the host, so you can select several files. Ctrl + drag, Shift + drag and Ctrl + mouse wheel work too. Before, Konnektor sent plain clicks and dropped the held key. Both computers need this version.
- Dragging past the edge of the picture no longer leaves the mouse button held down on the host.
- The viewing toolbar wraps in a narrow window, so none of its buttons is off screen.
- Help no longer points to the project README, which users can't open.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
