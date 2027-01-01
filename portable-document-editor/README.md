# Portable Document Editor

Opens and reads PDF documents on your own device, with search, thumbnails, contents and printing. Editing tools are coming in later versions.

**Version 0.1.0**, released 02/01/2027.

Website, help guide and web app: <https://brainstrust-pdf-editor.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [PortableDocumentEditor_0.1.0.apk](https://github.com/Geffish/brainstrust-releases/releases/download/portable-document-editor-v0.1.0/PortableDocumentEditor_0.1.0.apk) | 29.3 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [PortableDocumentEditor_0.1.0_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/portable-document-editor-v0.1.0/PortableDocumentEditor_0.1.0_web.zip) | 2.8 MB | The web app, for hosting on your own web server. |
| Windows portable | [PortableDocumentEditor_0.1.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/portable-document-editor-v0.1.0/PortableDocumentEditor_0.1.0_x64.portable.exe) | 6.0 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [PortableDocumentEditor_0.1.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/portable-document-editor-v0.1.0/PortableDocumentEditor_0.1.0_x64.setup.msi) | 5.1 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged portable-document-editor-v…](https://github.com/Geffish/brainstrust-releases/releases?q=portable-document-editor-v&expanded=true)

## What's new

The first version: a private PDF reader. Editing and saving come later.

#### Added

- Open PDF documents by choosing them, dropping them on the window, or from Windows' "Open with" and other Android apps, including password-protected documents.
- Smooth scrolling, zoom, fit to width or page, and rotate. Dimmed or dark pages for reading at night.
- Page thumbnails and the document's contents list in a side panel.
- Search with every match highlighted, and selecting and copying text.
- Printing of all pages or a range (Windows and web).
- Recent documents (Windows), and going back to the page you were on.

#### Security

- Documents never leave your device, and opening one never connects to the internet.
- Scripts, attachments and programs inside a document never run.
- Links show where they really go and ask before opening. Only web and email links are allowed.
- On Windows, the list of recent documents is encrypted for your Windows account.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
