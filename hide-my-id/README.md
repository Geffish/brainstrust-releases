# Hide My ID

Hides your phone's identity from the apps on it: switch the IMEI, IMSI and advertising ID that apps see, using saved profiles or random values, by hand or automatically when you arrive at a place.

**Version 0.1.0**, released 15/12/2026.

Website, help guide and web app: <https://brainstrust-hide-my-id.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [HideMyID_0.1.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/hide-my-id-v0.1.0/HideMyID_0.1.0.apk) | 20.3 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |

All versions: [releases tagged hide-my-id-v…](https://github.com/Geffish/brainstrust-releases/releases?q=hide-my-id-v&expanded=true)

## What's new

#### Added

- **Profiles**: save sets of IMEI, IMSI and advertising ID values for apps to see. Fixed profiles keep the same values (typed in or generated, with the IMEI check digit and IMSI network code worked out for you); random profiles make new values each time they're switched on. Leave an ID empty to keep its real value.
- **Now**: see whether the LSPosed module is active and which identity apps see, switch profiles with one tap, use a one-off random identity, or stop hiding.
- **Places**: switch a profile on, or stop hiding, when you arrive at or leave a place. Android watches places while the app is closed and after a restart, with an optional notification when a place switches profile.
- **Advertising ID**: opens Android's own page to reset or delete it, for apps the module doesn't cover.
- LSPosed module: on rooted phones with LSPosed, gives the apps you choose the active profile's IMEI, IMSI and advertising ID. Your mobile network still sees the real IMEI and IMSI.
- Settings: place notifications, and the network code (MCC + MNC) for random IMSIs.
- Help Guide topics: setting up the module, profiles and places.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
