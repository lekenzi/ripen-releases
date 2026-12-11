# Ripen

A calm focus timer that lives in your menu bar, with a jar that fills up as you work.

Pick a tag, start a session, and get on with it. When the time is up, a small Pip drops into your jar. Over days and weeks the jar fills with the work you actually did, and that is the whole reward: no streak to break, no score to chase.

![Ripen main window](assets/main.png)

## Features

- **Pomodoro, countdown or stopwatch.** Short and long breaks, auto-start if you like, and a gentle alarm when a break is due.
- **Menu bar first.** The time ticks in the menu bar (or system tray). Click it for a small popover; open the full window only when you want it.
- **The jar.** Every finished focus session drops a Pip into a jar with real physics. Full jars go on a shelf.
- **Tags and notes.** Say what each session was for and jot down how it went.
- **Statistics and timeline.** See your focus by day, week, month or year, split by tag.
- **Mini timer.** A small floating pill that stays above your other windows.
- **Shortcuts.** Start/pause, skip a break and open the popover from any app.

| Popover | Jar | Timeline |
| --- | --- | --- |
| ![Popover](assets/popover.png) | ![Jar](assets/jar.png) | ![Timeline](assets/timeline.png) |

## Download

Always the newest version:

| System | Download |
| --- | --- |
| macOS 13 or later (Apple silicon and Intel) | [Ripen_macOS_universal.dmg](https://github.com/lekenzi/ripen-releases/releases/latest/download/Ripen_macOS_universal.dmg) |
| Windows 10 or later (64-bit) | [Ripen_Windows_x64-setup.exe](https://github.com/lekenzi/ripen-releases/releases/latest/download/Ripen_Windows_x64-setup.exe) |
| Linux, Ubuntu 22.04 or later / glibc 2.35+ (64-bit) | [Ripen_Linux_amd64.AppImage](https://github.com/lekenzi/ripen-releases/releases/latest/download/Ripen_Linux_amd64.AppImage) |

The [latest release](https://github.com/lekenzi/ripen-releases/releases/latest) also has a `.deb`, a `.snap` and a Windows `.msi`. Older versions are on the [releases page](https://github.com/lekenzi/ripen-releases/releases).

**macOS only for now:** notifications with action buttons, blocking distracting apps during focus, calendar sync, launch at login and pausing when the screen locks. On Linux and Windows the timer, jar, tags, statistics, sounds, tray and shortcuts all work.

## Opening Ripen the first time

Ripen is free and made by one person, so the builds are not code-signed. Your system will warn you once.

**macOS**
1. Open the `.dmg` and drag Ripen to Applications.
2. In Applications, **right-click Ripen → Open**, then click **Open**.
   If there is no Open button, go to **System Settings → Privacy & Security**, scroll down and click **Open Anyway** next to the message about Ripen.
3. Still blocked? In Terminal:
   ```sh
   xattr -dr com.apple.quarantine /Applications/Ripen.app
   ```

**Windows**
Run the installer. If SmartScreen says "Windows protected your PC", click **More info → Run anyway**. Ripen installs for your user only and does not need administrator rights.

**Linux**
- AppImage: `chmod +x Ripen_Linux_amd64.AppImage` and run it.
- deb: `sudo apt install ./Ripen_*_amd64.deb`
- snap: `sudo snap install --dangerous ripen_*_amd64.snap` (`--dangerous` because the snap is not from the Snap Store).
- On GNOME, the tray icon needs the *AppIndicator and KStatusNotifierItem Support* extension.

## Verify your download

Each release has a `SHA256SUMS.txt`. Put it next to your download and run:

```sh
# macOS
shasum -a 256 -c SHA256SUMS.txt --ignore-missing
# Linux
sha256sum -c SHA256SUMS.txt --ignore-missing
```
```powershell
# Windows (PowerShell): compare with the line for your file in SHA256SUMS.txt
Get-FileHash .\Ripen_Windows_x64-setup.exe -Algorithm SHA256
```

## Privacy

- No account, no sign-in.
- No telemetry, analytics or crash reporting. Ripen does not connect to the internet.
- Your sessions, tags and notes are stored in a local database on your computer and never leave it.
- Calendar sync (macOS, off by default) writes events to a calendar you choose in the Calendar app. That calendar syncs however you have set it up, for example through iCloud.

## Feedback

Source code is not public. Issues and feedback are welcome here: [open an issue](https://github.com/lekenzi/ripen-releases/issues/new/choose).

Ripen is free to use. See [LICENSE](LICENSE).
