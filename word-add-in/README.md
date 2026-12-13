# BrainsTrust Word Add-In

Microsoft Word add-in with a BrainsTrust ribbon tab. Clean Up tidies double spaces, empty paragraphs, and spaces around tabs and at paragraph ends, in one undoable step.

**Version 1.0.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Office add-in with installer | [BrainsTrust-Word-Add-In-1.0.0.zip](https://github.com/Geffish/brainstrust-releases/releases/download/word-add-in-v1.0.0/BrainsTrust-Word-Add-In-1.0.0.zip) | 0.0 MB | Unzip it, close Word or Excel, then double-click Install.cmd. No administrator rights needed. |
| Word add-in | [BrainsTrustWord.dotm](https://github.com/Geffish/brainstrust-releases/releases/download/word-add-in-v1.0.0/BrainsTrustWord.dotm) | 0.0 MB | Microsoft Word for Windows template add-in. |

All versions: [releases tagged word-add-in-v…](https://github.com/Geffish/brainstrust-releases/releases?q=word-add-in-v&expanded=true)

## What's new

#### Added
- A Word add-in (`BrainsTrustWord.dotm`) with a **BrainsTrust** ribbon tab, in place of the old macro you had to paste into Word by hand.
- **Clean Up** tidies the selected text, or the whole document if nothing is selected: double spaces, empty paragraphs, spaces around tabs, and spaces at the end or start of paragraphs.
- Options are check boxes on the ribbon and are remembered; **Reset options** puts them back.
- One **Ctrl+Z** undoes a whole clean-up, and a message says how many characters were removed.
- Install.cmd installs it for the current user (no administrator rights), and `-Uninstall` removes it.

#### Changed
- Spaces before and after paragraph marks are now ribbon options instead of two questions on every run.
- It only tidies inside the selection when there is one, and stops safely on a protected document.
- Renamed the source from `WordClaenup.vba` (typo) to the add-in's modules in `src/`.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
