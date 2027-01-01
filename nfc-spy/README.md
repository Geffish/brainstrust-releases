# NFC Spy

Reads NFC tags and cards with your phone, showing their ID, chip type and every record stored on them, and writes text, links, email addresses, phone numbers and map locations to tags.

**Version 0.3.2**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-nfc-spy.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [NFCSpy_0.3.2.apk](https://github.com/Geffish/brainstrust-releases/releases/download/nfc-spy-v0.3.2/NFCSpy_0.3.2.apk) | 20.5 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |

All versions: [releases tagged nfc-spy-v…](https://github.com/Geffish/brainstrust-releases/releases?q=nfc-spy-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed. Cancelling a file picker did the same.

#### Security

- Android: your data goes into a cloud backup only when the phone can encrypt the backup itself first. Copying to a new phone still works.
- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
