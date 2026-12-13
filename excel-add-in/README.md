# BrainsTrust Excel Add-In

Toolbox add-in for Microsoft Excel for Windows: a BrainsTrust ribbon tab with 40 tools for drop-downs, text, clean-up, ranges, formulas and workbooks. Changes can be undone with Ctrl+Z.

**Version 2.1.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Office add-in with installer | [BrainsTrust-Excel-Add-In-2.1.0.zip](https://github.com/Geffish/brainstrust-releases/releases/download/excel-add-in-v2.1.0/BrainsTrust-Excel-Add-In-2.1.0.zip) | 0.4 MB | Unzip it, close Word or Excel, then double-click Install.cmd. No administrator rights needed. |
| Excel add-in | [BrainsTrust.xlam](https://github.com/Geffish/brainstrust-releases/releases/download/excel-add-in-v2.1.0/BrainsTrust.xlam) | 0.4 MB | Microsoft Excel for Windows add-in. |

All versions: [releases tagged excel-add-in-v…](https://github.com/Geffish/brainstrust-releases/releases?q=excel-add-in-v&expanded=true)

## What's new

13 more tools on the BrainsTrust ribbon tab:

- **Text:** Pad & Strip (7 becomes 007; strip leading zeros or trailing commas), Reverse Text ("Smith, John" becomes "John Smith").
- **Clean Up:** Find Cells (numbers stored as text, row or column differences, extra spaces, errors), Remove Empty (close up empty rows or columns inside a selection).
- **Range:** Transpose in place (in Swap & Flip), Paste to Visible cells (skips filtered rows), Cell Size (one width or height, or fit).
- **Formulas:** Formula Text (formulas to text and back), Formula Report (every formula, the sheets it uses, and #REF!, errors and external links flagged).
- **Workbook:** Links (break or update), Names (list; delete broken or unused), Protect Sheets (every sheet with one password).
- **View:** All Sheets menu (freeze panes, unfreeze, zoom, go to A1 on every sheet).

The cell tools can be undone with Ctrl+Z. Links, Names, Protect and All Sheets change the workbook and ask first where it matters.

#### Install (13 Dec 2026)
- Now downloadable from the public BrainsTrust releases page, as a zip with **Install.cmd**: unzip, close Excel, double-click. No administrator rights needed, and `Install.cmd -Uninstall` removes it.
- The installer unblocks the downloaded file, so Excel doesn't block its macros.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
