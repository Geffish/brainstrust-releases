# CyberShield



**Version 0.2.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows installer | [CyberShield_0.2.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/cybershield-v0.2.0/CyberShield_0.2.0_x64.setup.msi) | 6.6 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged cybershield-v…](https://github.com/Geffish/brainstrust-releases/releases?q=cybershield-v&expanded=true)

## What's new

#### Added

- Import a WireGuard `.conf` file on the VPN page. CyberShield reports anything it had to skip (IPv6 addresses, DNS search domains, PostUp/PostDown scripts, extra peers).
- The VPN page explains that CyberShield is a WireGuard client and needs a server from a provider or your own.
- A Help page with ten topics (F1).
- Signed in-app updates from the BrainsTrust releases repository, with a Settings → Updates card.
- A banner with **Restart as administrator** when a change needs administrator rights, and an Administrator rights card in Settings.

#### Changed

- CyberShield now starts as you, with no UAC prompt. Only firewall changes, blocking an address and connecting a VPN tunnel need administrator rights.
- Start with Windows uses your account's Run key instead of an elevated scheduled task, so it never prompts. The old task is removed when possible.
- Tunnel names are checked so they are always safe file names.
- The copyright holder is now BrainsTrust Software Development. The EULA and Privacy Policy (version 1.1) describe the optional update check.
- New README, brief and roadmap.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
