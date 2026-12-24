<p align="center"><img src="icon.png" width="128" alt="Planova icon"></p>

<h1 align="center">Planova</h1>

<p align="center">Study command center for Windows, by Adem Manai</p>

<p align="center"><a href="../../releases/latest"><b>Download the latest version</b></a></p>

Planova helps you plan a semester and prepare for exams. It is free for personal use, works offline and needs no account. Your data stays on your computer unless you choose to connect Google.

Planova was called Adem Flow until version 0.2.4.

## Features

- **Courses:** chapters, sections and topics with status, time estimates, notes, exercises and revision tracking.
- **Weekly planner:** drag and drop study sessions in day, week and month views.
- **Calendar, tasks and deadlines** in one place.
- **Focus timer:** free or Pomodoro, with a short reflection saved to your history.
- **Exam preparation:** stages, objectives, mock exams, and an honest check of whether the work still fits your available time.
- **Statistics** from your own study records.
- **Reminders** for sessions, deadlines and exams, with quiet hours.
- **Backups:** automatic and manual, with restore, export and import.
- **Google Calendar, Classroom and Gmail** (optional, see below).

## Screenshots

_Coming soon._

## Download and install

Requires Windows 10 or 11, 64-bit.

1. Download `Planova-<version>-win-x64-portable.zip` from the [latest release](../../releases/latest).
2. Right-click the file, choose **Extract All**, and pick a folder you want to keep.
3. Open the folder and run `Planova.exe`. There is nothing to install.

### "Windows protected your PC"

Windows SmartScreen may show this warning because Planova is not code-signed. If you downloaded it from this page and the checksum matches, choose **More info**, then **Run anyway**.

To check the file, run this in PowerShell in your download folder and compare the result with the SHA-256 in the release notes:

```powershell
Get-FileHash .\Planova-1.0.0-win-x64-portable.zip
```

### Updating

Close Planova, extract the new version and run it. Your data is kept in `%APPDATA%\Planova`, separate from the program folder.

**Coming from Adem Flow?** Close Adem Flow before you start Planova for the first time. Your data is copied over, and the old folder is left as it was.

## Google (optional)

Planova can show, edit and delete your Google Calendar events, import Classroom assignments and spot dates in Gmail. Classroom and Gmail access is read-only.

**You need your own Google Cloud client.** This version doesn't include one:

1. In the [Google Cloud console](https://console.cloud.google.com/), create a project and enable the Google Calendar, Classroom or Gmail API, whichever you want to use.
2. Set up the OAuth consent screen and add your own address as a test user.
3. Create an OAuth client ID of type **Desktop app**.
4. In Planova, open **Settings > Integrations > Use your own Google Cloud client (advanced)** and paste the client ID and secret.

Keep the client secret to yourself. While your Google project is in Testing mode, Google asks you to reconnect every 7 days.

The Google features have been tested with a simulated Google server, but **not yet with a real Google account**. Try them with a throwaway event first.

## Privacy

Your data stays on your computer, except what you choose to sync with Google Calendar, Classroom or Gmail. Planova then talks directly to Google, and Google's own terms apply. Planova has no server of its own and collects nothing. Your Google sign-in is stored encrypted on your computer.

## License

© 2026 Adem Manai. All rights reserved. Planova is free for personal use under the [End User License Agreement](EULA.txt). Please share the link to this page instead of the file itself. The source code is not public.
