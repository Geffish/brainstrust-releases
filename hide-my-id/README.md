# Hide My ID

Hides your phone's identity from the apps on it: switch the IMEI, IMSI and advertising ID that apps see, using saved profiles or random values, by hand or automatically when you arrive at a place.

**Version 0.1.1**, released 15/12/2026.

Website, help guide and web app: <https://brainstrust-hide-my-id.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [HideMyID_0.1.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/hide-my-id-v0.1.1/HideMyID_0.1.1.apk) | 20.3 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |

All versions: [releases tagged hide-my-id-v…](https://github.com/Geffish/brainstrust-releases/releases?q=hide-my-id-v&expanded=true)

## What's new

#### Fixed

- The LSPosed module now never changes the IDs seen by the phone, telephony, carrier, SIM, calling and dialler apps, Settings, System UI, Google Play services, the Play Store, or LSPosed, Magisk and KernelSU, even if they're ticked in LSPosed, so calls, texts, VoLTE, Wi-Fi calling and Google sign-in keep working and *#06# shows the real IMEI.
- If anything goes wrong inside an app the module covers, that app now gets the real value instead of an error.
- A problem in a background place switch, or between the screens and the Android side, is now logged and reported instead of closing Hide My ID. Your IDs stay as they were.

#### Added

- Help: a Safety section explaining what Hide My ID can and can't affect, and how to undo it.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
