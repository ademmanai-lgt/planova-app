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
- **Google Calendar and Classroom** (optional, see below).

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
Get-FileHash .\Planova-1.0.1-win-x64-portable.zip
```

### Updating

Close Planova, extract the new version and run it. Your data is kept in `%APPDATA%\Planova`, separate from the program folder.

**Coming from Adem Flow?** Close Adem Flow before you start Planova for the first time. Your data is copied over, and the old folder is left as it was.

## Google (optional)

Planova can show, edit and delete your Google Calendar events and import your Classroom assignments. Classroom access is read-only.

Open **Settings > Integrations**, choose the services and click **Connect Google account**. You sign in on Google's own page.

**Google has not reviewed Planova yet.** Until then, only people the developer has added as test users can sign in this way, and Google asks them to reconnect every 7 days.

If you are not a test user, you can use your own Google Cloud client:

1. In the [Google Cloud console](https://console.cloud.google.com/), create a project and enable the Google Calendar API, the Classroom API or both.
2. Set up the OAuth consent screen and add your own address as a test user.
3. Create an OAuth client ID of type **Desktop app**.
4. In Planova, open **Settings > Integrations > Advanced: use your own Google Cloud client** and paste the client ID and secret.

The Google features have been tested with a simulated Google server, but **not yet with a real Google account**. Try them with a throwaway event first.

Planova no longer uses Gmail. If you connected it in 1.0.0, disconnect Google with **Also revoke** switched on, then connect again.

## Privacy

Your data stays on your computer, except what you choose to sync with Google Calendar or Classroom. Planova then talks directly to Google, and Google's own terms apply. Planova has no server of its own and collects nothing. Your Google sign-in is stored encrypted on your computer. The full privacy policy is in [docs/privacy.html](docs/privacy.html).

## License

© 2026 Adem Manai. All rights reserved. Planova is free for personal use under the [End User License Agreement](EULA.txt). Please share the link to this page instead of the file itself. The source code is not public.
