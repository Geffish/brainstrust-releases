# Shift Scheduler

Desktop employee shift scheduler with multi-venue rosters and configurable pay rates

**Version 0.3.0**, released 13/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows installer | [ShiftScheduler_0.3.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/shift-scheduler-v0.3.0/ShiftScheduler_0.3.0_x64.setup.msi) | 5.1 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged shift-scheduler-v…](https://github.com/Geffish/brainstrust-releases/releases?q=shift-scheduler-v&expanded=true)

## What's new

#### Added
- Skills on employees (e.g. RSA, First aid) and an optional required skill per shift; the roster checks warn when the person rostered doesn't have it.
- Suggestions for open shifts: people who are set up for the venue, senior enough, skilled, not on leave, available, not already rostered and under their weekly limit, cheapest first and then fewest hours this week, with one-click Assign.
- Weekly wage budget per venue, with a roster warning when a week goes over it.
- Junior rates: a percentage of the configured adult rate per employee.
- Import public holidays from an .ics calendar file (Pay rates › Public holidays).
- Update checks (asked once): signed updates from https://github.com/Geffish/brainstrust-releases/tree/main/shift-scheduler.
- BrainsTrust start-up screens.

#### Changed
- Windows only, MSI installer only. 0.1.0's NSIS installer, macOS and Linux files are withdrawn.
- 0.1.0 installs need one manual update to 0.3.0 (0.1.0 had no update check).

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
