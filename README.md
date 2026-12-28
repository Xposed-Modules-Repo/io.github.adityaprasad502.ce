# ColorOS Enhancer

Small tweaks that make ColorOS better, all in one app. Everything is off until you turn it on.

![Overview of the features](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/main/images/overview.jpg)

<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases/latest"><img alt="Download the latest APK from GitHub" src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.adityaprasad502.ce?style=flat&amp;display_name=release&amp;label=Download%20APK%20from%20GitHub&amp;color=007EC6&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases"><img alt="Total downloads from GitHub" src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.adityaprasad502.ce/total?style=flat&amp;label=GitHub%20Downloads&amp;color=2EA44F&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://modules.lsposed.org/module/io.github.adityaprasad502.ce"><img alt="Get it on the LSPosed Module Repo" src="https://img.shields.io/badge/Get_it_on-LSPosed-FE7D37?style=flat&amp;logo=android&amp;logoColor=white"></a>
</p>

## Get started

You need a rooted phone with ColorOS 17 (Android 17) and LSPosed or Vector (`libxposed` API 102).

1. Install the app and turn on the module in your Xposed manager.
2. Select all three scopes: System UI, Notification Manager and System Framework.
3. Restart your phone, open the app and follow the setup.

The app checks for new versions twice a day if notifications are allowed, and can install them for you. After an update, tap the restart button if the app shows one.

## Features

### Battery and charging

| Feature | What it does |
|---|---|
| **Battery health** | Shows battery health, comparing your phone's figure with one worked out from your charges, and how long a full battery lasts and a charge takes, up to your charge limit. Keeps a year of charging history with charging speeds and graphs that open full screen and zoom, and has level and temperature alerts |
| **Bypass charging** | Powers your phone straight from the charger at a set level, when the battery gets hot, or in apps you choose. Can also let you turn Smart rapid charging on for one charge by holding the charging animation, and off by holding again |
| **Live charging stats** | Shows watts, current, temperature and time left on the lock screen and always-on display |
| **Custom battery display** | Changes the battery level and charging speed you see. Charging itself works as usual |

### Screen and lock

| Feature | What it does |
|---|---|
| **PIN pad** | Moves the PIN numbers around (each lock, after a wrong PIN or after every number) and can stop keys lighting up when tapped. For a PIN screen lock |
| **Wrong PIN log** | Tells you after unlocking if someone tried to get in, keeps when and how often, and can take their photo with the front camera, at the quality you pick. You choose how many photos to keep, mirror them or delete them. Nothing typed is kept |
| **Lock down** | One tap, or a nightly schedule, turns off fingerprint and face until you enter your PIN, pattern or password, even past the night hours. The lock screen says it's locked down, and you can be told when it did |
| **Caffeine** | A Control Center tile that stops the screen turning off for 5 minutes up to 3 hours, or until you lock. A countdown, as a live alert if you like, lets you add time or stop it |

### Apps

| Feature | What it does |
|---|---|
| **Share without floating** | ColorOS can open apps in a floating window when you share to them. The ones you choose open full screen instead. Needed only while ColorOS's "Share via floating window" is on |
| **App update screen** | When an app updates while it's open, shows its icon, name and version and who is updating it, in the app's own colors, instead of a white flash |

### Privacy

| Feature | What it does |
|---|---|
| **Clipboard access** | Lets apps you choose, such as KDE Connect, read what you copy from the background, and hides the paste pop-up. Each covers only the apps you pick, or every app except some |
| **Tracker-free links** | Removes known tracking from links you copy or share, right on your phone |
| **Screenshots anywhere** | Lets you screenshot, record and mirror apps that block it, without Android telling them. Covers only the apps you pick, or every app except some |

### Notifications

| Feature | What it does |
|---|---|
| **Notification extras** | Copies login codes with one tap, shows what time each notification came in, and improves notification history |
| **Notification word filters** | Hides or replaces words, names and photos in notifications, always or on a schedule |

### Status bar

| Feature | What it does |
|---|---|
| **Clock and date** | Adds the date or weekday next to the time, and keeps seconds on for longer |
| **Network speed** | Restyles the speed in the status bar: download and upload apart, bits or bytes, text size, hidden when idle, and how often it updates |
| **Signal icon** | Moves or hides the 5G or 4G label and its `+`, and hides the data arrows or the VoLTE mark |
| **Status bar icons** | Hides Wi-Fi, battery, hotspot, location and other icons ColorOS has no switch for |

### Sound

| Feature | What it does |
|---|---|
| **Sound for each app** | Plays each app on the output you pick, with a volume slider for each device |
| **Pause on mute** | Pauses your music or video when the volume hits zero |

**Storage and backup**, in the app's settings:

- Saves your settings, charging history and wrong PIN log in one file, and brings them back
- Marks charges from another phone or a changed file as imported, and leaves them out of battery health and monthly totals. After a factory reset you can count your own again
- Shows what takes up space, and can clear the cache or reset the app

You can also add a Control Center tile and hide the app icon.

## Good to know

- **Use at your own risk.** There is no warranty, and I'm not responsible for bootloops, data loss, missed notifications or other problems. Keep a way to turn the module off, such as ADB or recovery.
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

Questions, bugs or ideas? Join the [Telegram group](https://realczy.t.me). My portfolio is at [a.devh.in](https://a.devh.in).
