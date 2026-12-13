# Quiz Master

Party and quiz-night games for one shared screen: a phrase puzzle with a spinning wheel, and true-or-false trivia decided by a coin flip.

**Version 1.1.1**, released 13/12/2026.

Website, help guide and web app: <https://brainstrust-quiz-master.web.app>

| Download | File | Size | Notes |
|---|---|---|---|
| Android | [QuizMaster_1.1.1.apk](https://github.com/Geffish/brainstrust-releases/releases/download/quiz-master-v1.1.1/QuizMaster_1.1.1.apk) | 20.5 MB | For Android 7.0 and later. Allow installs from your browser or file manager when asked. |
| Web app | [QuizMaster_1.1.1_web.zip](https://github.com/Geffish/brainstrust-releases/releases/download/quiz-master-v1.1.1/QuizMaster_1.1.1_web.zip) | 0.4 MB | The web app, for hosting on your own web server. |
| Windows portable | [QuizMaster_1.1.1_x64.portable.exe](https://github.com/Geffish/brainstrust-releases/releases/download/quiz-master-v1.1.1/QuizMaster_1.1.1_x64.portable.exe) | 3.8 MB | Runs without installing, from any folder or USB stick. Keeps its data in a data folder beside it. |
| Windows installer | [QuizMaster_1.1.1_x64.setup.msi](https://github.com/Geffish/brainstrust-releases/releases/download/quiz-master-v1.1.1/QuizMaster_1.1.1_x64.setup.msi) | 3.8 MB | Installs for you only (no administrator rights needed), or for all users. Updates itself. |

Windows files need Microsoft Edge WebView2, which is built into Windows 10 and 11. They aren't code-signed yet, so Windows SmartScreen may warn first: choose **More info**, then **Run anyway**.

All versions: [releases tagged quiz-master-v…](https://github.com/Geffish/brainstrust-releases/releases?q=quiz-master-v&expanded=true)

## What's new

#### Fixed

- Update checks fall back to the GitHub copy of the update feed when the website can't be reached.
- Security: a newer JSON library (serde_json 1.0.157) fixes three reported flaws in reading JSON.

---
© BrainsTrust Software Development. All rights reserved. Support: geffish67@gmail.com
