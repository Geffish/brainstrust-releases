# Konnektor



**Version 1.3.0**, released 01/01/2027.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows installer | [Konnektor_1.3.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/konnektor-v1.3.0/Konnektor_1.3.0_x64.setup.msi) | 4.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged konnektor-v…](https://github.com/Geffish/brainstrust-releases/releases?q=konnektor-v&expanded=true)

## What's new

#### Security

- Saved passwords are now encrypted by Windows for your account. Passwords saved by earlier versions are encrypted the first time this version starts. A connections file copied to another PC or Windows account no longer gives its passwords away: type the password again there.
- The password check between the two computers is new (SPAKE2). Somebody who records a connection, or runs the relay it goes through, can no longer use the recording to guess the password, and the viewer now checks the host too. Messages can't be repeated, reordered or relabelled on the way.
- Hosting no longer opens a port in your router to the whole internet by itself. If you connect over the internet without a Session Code or a VPN, tick **Open this port to the internet through my router** before you start hosting.
- The relay server that comes with Konnektor (1.0.3) drops connections that say nothing for 10 seconds, so they can't pile up and block it. To update a relay you already run, save it again from Help.
- **Both computers need this version.** Version 1.2 and earlier can't connect to 1.3, and Konnektor says so when it meets one.
- The app's window now only loads content that comes with the app, so text from a file or the internet can't run as a program in it.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
