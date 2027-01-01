# Household Inventory Manager

Keeps a list of your household's belongings: what each item is, where it is, where it's going when you move, how many there are, what they're worth, and a photo.

**Version 1.4.2**, released 01/01/2027.

Website, help guide and web app: <https://brainstrust-household-inventory-manager.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Web app | [HouseholdInventoryManager_1.4.2_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/household-inventory-manager-v1.4.2/HouseholdInventoryManager_1.4.2_web.zip) | 0.7 MB | The web app, for hosting on your own web server. |
| Windows portable | [HouseholdInventoryManager_1.4.2_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/household-inventory-manager-v1.4.2/HouseholdInventoryManager_1.4.2_x64.portable.exe) | 4.0 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [HouseholdInventoryManager_1.4.2_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/household-inventory-manager-v1.4.2/HouseholdInventoryManager_1.4.2_x64.setup.msi) | 3.1 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged household-inventory-manager-v…](https://github.com/Geffish/brainstrust-releases/releases?q=household-inventory-manager-v&expanded=true)

## What's new

#### Fixed

- Boxes no longer close while you're using them. Pressing in a field and letting go outside the box, as when selecting text, closed it and lost what you'd typed. Cancelling a file picker did the same.
- Double-clicking a word in a table field selects it, instead of opening the item and closing the field.

#### Security

- Updated the libraries inside the app that had known vulnerabilities, and removed the developer's folder names from the app's files.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
