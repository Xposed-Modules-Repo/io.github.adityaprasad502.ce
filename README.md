# ColorOS Enhancer

Small tweaks that make ColorOS better, all in one simple app. Everything is off until you turn it on.

![Overview of the features](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/main/images/overview.jpg)

**Download:** [GitHub Releases](https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases) · [LSPosed Module Repo](https://modules.lsposed.org/module/io.github.adityaprasad502.ce)

## What you need

- A rooted phone with ColorOS 17 (Android 17). Tested on OnePlus 13R.
- LSPosed or Vector with `libxposed` API 102

## Set up

1. Install the app and turn on the module in your Xposed manager.
2. Select both scopes: System UI (`com.android.systemui`) and Notification Manager (`com.oplus.notificationmanager`).
3. Restart your phone, then open the app and follow the setup.

After an update, open the app and tap **Restart System UI**.

## Features

### Battery and charging

| Feature | What it does |
|---|---|
| **Battery health** | Measures health from real charges, keeps a year of charging history, and alerts you at a set level or temperature |
| **Bypass charging** | Powers your phone straight from the charger at a set level, when the battery gets hot, or in apps you choose |
| **Custom battery display** | Changes the battery level and charging speed you see, with optional decimals in the charging animation |

### Lock screen and status bar

| Feature | What it does |
|---|---|
| **Live charging stats** | Shows watts, current, temperature and time left on the lock screen and always-on display |
| **Shuffled PIN pad** | Moves the PIN numbers around each time the lock screen appears |
| **Clock and date** | Adds the date or weekday next to the time, and keeps seconds on for longer |

### Notifications and links

| Feature | What it does |
|---|---|
| **Notification extras** | Copies login codes with one tap, shows exact times, and improves notification history |
| **Notification word filters** | Hides or replaces words, names and photos in notifications, always or on a schedule |
| **Tracker-free links** | Removes tracking from links you copy, right on your phone |

### Sound

| Feature | What it does |
|---|---|
| **Sound for each app** | Plays each app on the output you pick, with a volume slider for each device |
| **Pause on mute** | Pauses your music or video when the volume hits zero |

You can also back up all your settings to one file, add a Control Center tile and hide the app icon.

## Good to know

- **Use at your own risk.** There is no warranty, and I'm not responsible for bootloops, data loss, missed notifications or other problems. Keep a way to turn the module off, such as ADB or recovery.
- **Safe mode:** if System UI keeps crashing, every feature is paused so your phone stays usable.
- **Other phones:** features your phone doesn't support are marked in the app and stay off.
- **PIN pad:** after a reboot, the numbers stay in their usual order until you unlock once.
- **Battery:** the custom display only changes what you see. Charging limits and heat protection work as usual.
- **Privacy:** your settings and activity stay on your phone. The app only goes online to check for updates and download tracker lists.

This is an unofficial project, not affiliated with OPPO or OnePlus. ColorOS is a trademark of OPPO.

## Support

Questions, bugs or ideas? Join the [Telegram group](https://realczy.t.me) or visit [a.devh.in](https://a.devh.in).
