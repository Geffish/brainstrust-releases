# Network Planner

Design networks on screen, configure every device through forms or a built-in command line, and test them with a packet-level simulator.

**Version 1.4.0**, released 29/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows portable | [NetworkPlanner_1.4.0_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/network-planner-v1.4.0/NetworkPlanner_1.4.0_x64.portable.exe) | 3.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [NetworkPlanner_1.4.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/network-planner-v1.4.0/NetworkPlanner_1.4.0_x64.setup.msi) | 2.9 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged network-planner-v…](https://github.com/Geffish/brainstrust-releases/releases?q=network-planner-v&expanded=true)

## What's new

#### Added

- VPN tunnels: IPsec between routers and firewalls, and WireGuard for sites and computers. One button sets up both ends and tests the tunnel.
- The packet view shows encrypted packets as each device sees them: only the two ends of a tunnel can read what's inside.
- VPN commands on the command line, and checks that explain why a tunnel won't come up.
- My devices: add your own devices to the catalogue with a form, by copying a real one, or by saving one from the drawing with all its settings. Share them as a file.
- An example of two offices and a home worker joined by VPNs.

#### Fixed

- In rare cases a damaged design file could crash the app when opened.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
