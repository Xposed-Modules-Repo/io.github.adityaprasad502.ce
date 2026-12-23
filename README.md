# ColorOS Enhancer

Small tweaks that make ColorOS better, all in one simple app. Everything is off until you turn it on.

![Overview of the features](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/main/images/overview.jpg)

**Download:** [GitHub Releases](https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases) · [LSPosed Module Repo](https://modules.lsposed.org/module/io.github.adityaprasad502.ce)

## What you need

- A rooted phone with ColorOS 17 (Android 17). Tested on OnePlus 13R.
- LSPosed or Vector with `libxposed` API 102

## Set up

1. Install the app and turn on the module in your Xposed manager.
2. Select all three scopes: System UI (`com.android.systemui`), Notification Manager (`com.oplus.notificationmanager`) and System Framework (`system`). If one isn't ticked, the app tells you which.
3. Restart your phone, then open the app and follow the setup.

After an update, open the app and tap the restart button it offers. With root access it restarts your phone or System UI, whichever is needed. Without root, restart your phone.

## Features

### Battery and charging

| Feature | What it does |
|---|---|
| **Battery health** | Measures health from real charges, estimates how long a full battery lasts, keeps a year of charging history, and alerts you at a set level or temperature |
| **Bypass charging** | Powers your phone straight from the charger at a set level, when the battery gets hot, or in apps you choose |
| **Live charging stats** | Shows watts, current, temperature and time left on the lock screen and always-on display |
| **Custom battery display** | Changes the battery level and charging speed you see, with optional decimals in the charging animation |

### Privacy and security

| Feature | What it does |
|---|---|
| **Shuffled PIN pad** | Moves the PIN numbers around each time the lock screen appears |
| **Clipboard access** | Lets the apps you choose, such as KDE Connect, read what you copy while they're in the background, and hides the "pasted from your clipboard" pop-up for apps you pick separately |
| **Tracker-free links** | Removes tracking from links you copy or share, right on your phone. Very long copied text (over 8,192 characters) is left as it is |
| **Screenshots anywhere** | Lets you screenshot, record and mirror the apps you choose (or all apps), even if they block it, and stops them getting Android's screenshot and recording notices |

### Notifications

| Feature | What it does |
|---|---|
| **Notification extras** | Copies login codes with one tap, shows exact times, and improves notification history |
| **Notification word filters** | Hides or replaces words, names and photos in notifications, always or on a schedule |

### Status bar

| Feature | What it does |
|---|---|
| **Clock and date** | Adds the date or weekday next to the time, and keeps seconds on for longer |
| **Network speed** | Restyles the speed in the status bar: download and upload apart, bits or bytes, text size, and hidden when idle |

### Sound

| Feature | What it does |
|---|---|
| **Sound for each app** | Plays each app on the output you pick, with a volume slider for each device |
| **Pause on mute** | Pauses your music or video when the volume hits zero |

You can also back up all your settings to one file, add a Control Center tile and hide the app icon.

## Good to know

- **Use at your own risk.** There is no warranty, and I'm not responsible for bootloops, data loss, missed notifications or other problems. Keep a way to turn the module off, such as ADB or recovery.
- **Safe mode:** if System UI keeps crashing, features are paused so your phone stays usable. If your phone keeps restarting, the System Framework features pause too, and the app offers to turn them back on.
- **Other phones:** features your phone doesn't support are marked in the app and stay off.
- **Screenshots and clipboard:** both need System Framework, and only affect the apps you pick, unless you choose **All apps**. An app allowed to read in the background can see everything you copy, so pick only ones you trust. An app that can see your photos could still notice a new screenshot.
- **Uninstalled apps:** they drop out of your app lists by themselves. A notification filter left with no apps is switched off, not deleted.
- **PIN pad:** after a reboot, the numbers stay in their usual order until you unlock once.
- **Battery:** the custom display only changes what you see. Charging limits and heat protection work as usual.
- **Privacy:** your settings and activity stay on your phone. The app only goes online to check for updates and download tracker lists.

This is an unofficial project, not affiliated with OPPO or OnePlus. ColorOS is a trademark of OPPO.

## Support

Questions, bugs or ideas? Join the [Telegram group](https://realczy.t.me) or visit [a.devh.in](https://a.devh.in).
