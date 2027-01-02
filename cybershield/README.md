# CyberShield



**Version 0.3.3**, released 02/01/2027.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows installer | [CyberShield_0.3.3_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/cybershield-v0.3.3/CyberShield_0.3.3_x64.setup.msi) | 5.7 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged cybershield-v…](https://github.com/Geffish/brainstrust-releases/releases?q=cybershield-v&expanded=true)

## What's new

#### Fixed

- Programs on this PC talking to each other (127.0.0.1) no longer raise a critical "Possible port scan detected" alert or lower the Security Score.
- The "Connection to suspicious port" alert no longer appears for programs on this PC talking to each other, such as software testing tools on port 4444.
- A connection to a suspicious port raises one alert, not a new one every two seconds while it stays open.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
