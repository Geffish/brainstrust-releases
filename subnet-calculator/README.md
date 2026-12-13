# Subnet Calculator

Plans IPv4 and IPv6 networks: subnets, VLSM and address details.

**Version 1.2.1**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-subnet-calculator.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [SubnetCalculator_1.2.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/subnet-calculator-v1.2.1/SubnetCalculator_1.2.1.apk) | 20.1 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [SubnetCalculator_1.2.1_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/subnet-calculator-v1.2.1/SubnetCalculator_1.2.1_web.zip) | 0.3 MB | The web app, for hosting on your own web server. |
| Windows portable | [SubnetCalculator_1.2.1_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/subnet-calculator-v1.2.1/SubnetCalculator_1.2.1_x64.portable.exe) | 3.7 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [SubnetCalculator_1.2.1_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/subnet-calculator-v1.2.1/SubnetCalculator_1.2.1_x64.setup.msi) | 3.7 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged subnet-calculator-v…](https://github.com/Geffish/brainstrust-releases/releases?q=subnet-calculator-v&expanded=true)

## What's new

#### Fixed

- Update checks fall back to the GitHub copy of the update feed when the website can't be reached.
- Security: a newer JSON library (serde_json 1.0.157) fixes three reported flaws in reading JSON.

#### Changed

- The route summary shows the extra addresses as a short "x of y" figure.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
