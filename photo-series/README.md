# Photo Series



**Version 0.4.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [PhotoSeries_0.4.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/photo-series-v0.4.0/PhotoSeries_0.4.0.apk) | 31.9 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Windows installer | [PhotoSeries_0.4.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/photo-series-v0.4.0/PhotoSeries_0.4.0_x64.setup.msi) | 15.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged photo-series-v…](https://github.com/Geffish/brainstrust-releases/releases?q=photo-series-v&expanded=true)

## What's new

#### Added

- Map: a new Map tab shows every geotagged photo as a dot; click one for its
  thumbnail and Open. The OpenStreetMap street map behind the dots is loaded
  only when you switch it on.
- Duplicates: a new Duplicates tab finds exact copies (same file content) and
  similar photos (resized, re-saved or edited copies, near-identical shots)
  across the whole library, best copy first, with the space the extra copies
  use. It only reads; nothing is moved or deleted. RAW+JPEG pairs are not
  counted.
- Update checks: the app asks once whether to check for new versions; Windows
  installs signed updates when you agree, Android opens the download page.
  Settings › Updates has Check now.

#### Changed

- The Android APK is built for 64-bit ARM phones only (almost every phone
  from the last eight years) and release builds strip debug symbols, so it is
  a fraction of 0.3.0's 173 MB. The Google Play bundle (AAB) still covers
  every CPU type.
- Downloads moved to https://github.com/Geffish/brainstrust-releases/tree/main/photo-series.
- Privacy Policy 1.1 (map background, update checks).

#### Notes

- Android: 0.3.0 was the first release signed with the real key. If you
  installed an earlier version, uninstall it once before installing 0.4.0.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
