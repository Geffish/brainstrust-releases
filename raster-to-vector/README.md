# Raster to Vector

Turns a picture made of pixels into a vector drawing that scales cleanly, for cutting machines, laser engravers, sign-making, printing and CAD.

**Version 1.1.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-raster-to-vector.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [RasterToVector_1.1.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/raster-to-vector-v1.1.0/RasterToVector_1.1.0.apk) | 20.3 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [RasterToVector_1.1.0_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/raster-to-vector-v1.1.0/RasterToVector_1.1.0_web.zip) | 0.4 MB | The web app, for hosting on your own web server. |
| Windows portable | [RasterToVector_1.1.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/raster-to-vector-v1.1.0/RasterToVector_1.1.0_x64.portable.exe) | 3.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [RasterToVector_1.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/raster-to-vector-v1.1.0/RasterToVector_1.1.0_x64.setup.msi) | 3.8 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged raster-to-vector-v…](https://github.com/Geffish/brainstrust-releases/releases?q=raster-to-vector-v&expanded=true)

## What's new

#### Added

- **Batch conversion:** choose **Batch** to trace many pictures, or every picture in a folder, with the current trace settings, and save the drawings in one zip file.
- SVG and DXF files have **one layer for each colour**, so a cutting machine or laser can do one colour at a time (Settings → Tracing to turn it off).
- **Node counts:** the line under the drawing and each palette swatch show how many nodes there are.

#### Changed

- Updates and downloads now come from the public BrainsTrust releases page on GitHub.
- If the app's website can't be reached, update checks use the public BrainsTrust releases page on GitHub instead.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
