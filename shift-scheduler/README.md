# Shift Scheduler

Desktop employee shift scheduler with multi-venue rosters and configurable pay rates

**Version 0.4.0**, released 29/12/2026.

| Download | File | Size | Notes |
|---|---|---|---|
| Windows installer | [ShiftScheduler_0.4.0_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/shift-scheduler-v0.4.0/ShiftScheduler_0.4.0_x64.setup.msi) | 4.2 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged shift-scheduler-v…](https://github.com/Geffish/brainstrust-releases/releases?q=shift-scheduler-v&expanded=true)

## What's new

#### Added

- Timesheets: record actual start, finish and break against each rostered shift, approve them, and see the difference in hours and cost. Export timesheets, or a payroll summary costed from actual times (rostered times where nothing was recorded).
- Reports: labour cost for any period by venue, shift role, employment type or person, with a weekly cost chart (and the venue's budget line), as rostered or as worked. Export to CSV.
- Day view on the roster: a timeline of the day's shifts, including overnight shifts from the day before, with the number of people on each half hour and a flag where no manager is on.
- Junior rates by age: an age-bracket table (Pay rates › Junior rates by age) and a date of birth on employees. Age is worked out on each shift's date; a junior percentage set on the employee still takes priority.
- Public holidays can apply to one venue only, for venues in different states or regions. Imports can target a venue.
- Keyboard roster editing: arrow keys move between cells, Enter or N adds a shift, Ctrl+arrow moves a shift and Ctrl+Shift+arrow copies it, Delete removes it. The shortcuts are listed under the roster.

#### Changed

- Copying last week, or copying or moving a shift to another day or person, no longer carries its timesheet with it.

- Every screen now scrolls to content below or beside the window, by mouse wheel (Shift + wheel sideways), touchpad, swipe or keyboard, not only with Tab. Scroll bars are hidden unless a list or log needs one.
- Click and drag any screen with the mouse to scroll it up, down, left or right when part of it is out of view. Buttons, fields, sliders and text selection work as before.
- The sidebar scrolls on short windows.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
