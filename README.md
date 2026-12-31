# ColorOS Enhancer

Small tweaks that make ColorOS better, all in one app. Everything is off until you turn it on.

[![Overview of the features, with the downloads so far](https://raw.githubusercontent.com/adityaprasad502/CE-Xposed/stats/overview.svg)](https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce)

<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases/latest"><img alt="Download the latest APK from GitHub" src="https://shieldcn.dev/badge/dynamic/json.svg?url=https%3A%2F%2Fapi.github.com%2Frepos%2FXposed-Modules-Repo%2Fio.github.adityaprasad502.ce%2Freleases%2Flatest&amp;query=%24.name&amp;prefix=v&amp;size=lg&amp;color=FF4D12&amp;split=true&amp;labelColor=F1ECE1&amp;labelTextColor=161412&amp;logo=github&amp;logoColor=161412&amp;label=Download%20the%20latest%20APK"></a>
</p>

## Get started

You need a rooted phone with ColorOS 17 (Android 17) and LSPosed or Vector (`libxposed` API 102).

1. Install the app and turn on the module in your Xposed manager.
2. Select all five scopes: System UI, System Framework, Notification Manager, System Launcher and Settings.
3. Restart your phone, open the app and follow the setup.

The app can check for new versions and install them for you. After an update, tap the restart button if it shows one.

**Does the app keep asking for a scope you've already selected?** Your root manager app may be hiding modules from it. In that app, find that scope (such as System Launcher), stop hiding modules from it, then restart your phone.

## Features

### Battery and charging

| Feature | What it does |
|---|---|
| **Battery health** | Shows its health, how long it lasts and charging times, with two years of history, graphs and alerts |
| **Bypass charging** | Powers your phone straight from the charger at a set level, when the battery gets hot, or in chosen apps |
| **Live charging stats** | Watts, current, temperature and time left on the lock screen. Can also start Smart rapid charging when you hold the charging animation |
| **Custom battery display** | Changes the battery level and charging speed you see, not the charging itself |

### Screen and lock

| Feature | What it does |
|---|---|
| **PIN pad** | Shuffles the numbers on the PIN lock screen and can stop keys lighting up |
| **Wrong PIN log** | Tells you when someone tried to unlock your phone, with a photo if you like |
| **Lock down** | Turns off fingerprint and face unlock with one tap or every night, until you enter your PIN, pattern or password |
| **Caffeine** | Control Center tile that keeps the screen on for a set time |
| **Wake log** | Shows what woke your screen, when and how often |

### Apps

| Feature | What it does |
|---|---|
| **Share without floating** | Opens chosen apps full screen when you share to them, not in a floating window |
| **App update screen** | Shows the app's icon and version while it updates, instead of a white flash. Can also notify you |
| **RAM in Recents** | Shows free and total memory in recent apps |
| **App info** | Adds an Open button, version code, install dates and more to each app's info page |

### Privacy

| Feature | What it does |
|---|---|
| **Clipboard access** | Lets chosen apps, such as KDE Connect, read what you copy in the background, and hides the paste pop-up |
| **Tracker-free links** | Removes known tracking from links you copy or share |
| **Screenshots** | Lets you capture apps that block it, or blocks capture in apps you choose |

### Notifications

| Feature | What it does |
|---|---|
| **Notification extras** | Copies login codes with one tap, shows arrival times and improves notification history |
| **Notification word filters** | Hides or replaces words, names and photos in notifications |

### Status bar

| Feature | What it does |
|---|---|
| **Clock and date** | Adds the date or weekday next to the time, and keeps seconds on for longer |
| **Network speed** | Changes how the speed looks, when it hides and how often it updates |
| **Signal icon** | Moves or hides the 5G or 4G label, data arrows and VoLTE mark |
| **Status bar icons** | Hides icons ColorOS has no switch for, such as Wi-Fi, battery and location |

### Sound

| Feature | What it does |
|---|---|
| **Sound for each app** | Plays each app on the output you pick, with a volume slider for each device |
| **Pause on mute** | Pauses music and video when the volume hits zero |

### In the app's settings

- Back up and restore your settings, battery history and wrong PIN log in one file
- See what takes up space, and clear the cache or reset the app
- Add a Control Center tile, show the app in ColorOS Settings or hide its icon

## Good to know

- **Use at your own risk.** There is no warranty, and I'm not responsible for bootloops, data loss or other problems. Keep a way to turn the module off, such as ADB or recovery.
- **Safe mode:** if System UI or your phone keeps crashing, the app pauses its features. Crashes caused by something else may carry on.
- **Other phones:** some features may not work on yours.
- **Privacy:** your settings and activity stay on your phone. An app you let read the clipboard sees everything you copy.

<details>
<summary><b>Permissions</b></summary>

| Permission | What it's for |
|---|---|
| Internet, view network connections, run at startup | Checking for new versions and tracker lists. Nothing about you is uploaded |
| Notifications, live alerts (optional) | New version notices and the Caffeine countdown |
| Install unknown apps, update without asking (optional) | Updating from inside the app |
| Root access (optional) | Restarting for you and opening status bar icon settings |

The background checks are switches you can turn off in the app.

</details>

This is an unofficial project, not affiliated with OPPO or OnePlus. ColorOS is a trademark of OPPO.

## Support

Found a bug or have an idea? [Open an issue](https://github.com/adityaprasad502/CE-Xposed/issues). For questions, join the [Telegram group](https://realczy.t.me). My portfolio is at [a.devh.in](https://a.devh.in).
