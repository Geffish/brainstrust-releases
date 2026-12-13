# Household Inventory Manager

Keeps a list of your household's belongings: what each item is, where it is, where it's going when you move, how many there are, what they're worth, and a photo.

**Version 1.2.0**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-household-inventory-manager.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Web app | [HouseholdInventoryManager_1.2.0_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/household-inventory-manager-v1.2.0/HouseholdInventoryManager_1.2.0_web.zip) | 0.5 MB | The web app, for hosting on your own web server. |
| Windows portable | [HouseholdInventoryManager_1.2.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/household-inventory-manager-v1.2.0/HouseholdInventoryManager_1.2.0_x64.portable.exe) | 3.9 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [HouseholdInventoryManager_1.2.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/household-inventory-manager-v1.2.0/HouseholdInventoryManager_1.2.0_x64.setup.msi) | 3.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged household-inventory-manager-v…](https://github.com/Geffish/brainstrust-releases/releases?q=household-inventory-manager-v&expanded=true)

## What's new

#### Added

- **Insurance report:** a new print layout with the number of items and their total value, then every item with its photo, value, quantity, purchase date, serial number and location.
- **Box labels** for moving: two to a page, one for each destination (or location), with the name in big letters, the items going there, and a QR code a phone can read.
- **Bought** (purchase date) and **Serial or model number** for each item, in the item window, the details, printouts, and CSV export and import. Files without them stay exactly as 1.0 wrote them.
- Help on taking photos with a phone through the web app.

#### Changed

- Updates and downloads now come from the public BrainsTrust releases page on GitHub, so update checks work for everyone.
- If the app's website can't be reached, update checks use the public BrainsTrust releases page on GitHub instead.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
