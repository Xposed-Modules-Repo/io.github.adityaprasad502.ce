# ColorOS Enhancer

Small tweaks that make ColorOS better, all in one simple app. Everything is off until you turn it on.

![Overview of the features](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/main/images/overview.jpg)

<p align="center">
  <a href="https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases/latest"><img alt="Download the latest APK from GitHub" src="https://img.shields.io/github/v/release/Xposed-Modules-Repo/io.github.adityaprasad502.ce?style=flat&amp;display_name=release&amp;label=Download%20APK%20from%20GitHub&amp;color=007EC6&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases"><img alt="Total downloads from GitHub" src="https://img.shields.io/github/downloads/Xposed-Modules-Repo/io.github.adityaprasad502.ce/total?style=flat&amp;label=GitHub%20Downloads&amp;color=2EA44F&amp;logo=github&amp;logoColor=white"></a>
  <a href="https://modules.lsposed.org/module/io.github.adityaprasad502.ce"><img alt="Get it on the LSPosed Module Repo" src="https://img.shields.io/badge/Get_it_on-LSPosed-FE7D37?style=flat&amp;logo=android&amp;logoColor=white"></a>
</p>

## What you need

- A rooted phone with ColorOS 17 (Android 17)
- LSPosed or Vector with `libxposed` API 102

## Set up

1. Install the app and turn on the module in your Xposed manager.
2. Select all three scopes: System UI, Notification Manager and System Framework.
3. Restart your phone, then open the app and follow the setup.

The app checks for new versions twice a day if notifications are allowed, and can install them for you. After an update, tap the restart button if the app shows one.

## Features

### Battery and charging

| Feature | What it does |
|---|---|
| **Battery health** | Shows battery health and how long a full battery lasts and a full charge takes, keeps a year of charging history, and has level and temperature alerts |
| **Bypass charging** | Powers your phone straight from the charger at a set level, when the battery gets hot, or in apps you choose |
| **Live charging stats** | Shows watts, current, temperature and time left on the lock screen and always-on display |
| **Custom battery display** | Changes the battery level and charging speed you see. Charging itself works as usual |

### Screen and lock

| Feature | What it does |
|---|---|
| **PIN pad** | Moves the PIN numbers around (each lock, after a wrong PIN or after every number) and can stop keys lighting up when tapped. For a PIN screen lock |
| **Wrong PIN log** | Tells you after unlocking if someone tried to get in, keeps when and how often, and can take their photo with the front camera, at the quality you pick. You choose how many photos to keep, mirror them or delete them. Nothing typed is kept |
| **Lock down** | One tap, or a nightly schedule, turns off fingerprint and face until you enter your PIN, pattern or password, even past the night hours. The lock screen says it's locked down, and you can be told when it did |
| **Caffeine** | A Control Center tile that stops the screen turning off for 5 or 15 minutes, an hour, or until you lock. A countdown, as a live alert if you like, lets you add time or stop it |

### Privacy

| Feature | What it does |
|---|---|
| **Clipboard access** | Lets apps you choose, such as KDE Connect, read what you copy from the background, and hides the paste pop-up |
| **Tracker-free links** | Removes known tracking from links you copy or share, right on your phone |
| **Screenshots anywhere** | Lets you screenshot, record and mirror apps that block it, and stops Android's screenshot and recording notices to them |

### Notifications

| Feature | What it does |
|---|---|
| **Notification extras** | Copies login codes with one tap, shows what time each notification came in, and improves notification history |
| **Notification word filters** | Hides or replaces words, names and photos in notifications, always or on a schedule |

### Status bar

| Feature | What it does |
|---|---|
| **Clock and date** | Adds the date or weekday next to the time, and keeps seconds on for longer |
| **Network speed** | Restyles the speed in the status bar: download and upload apart, bits or bytes, text size, and hidden when idle |
| **Signal icon** | Moves or hides the 5G or 4G label and its `+`, and hides the data arrows or the VoLTE mark |
| **Status bar icons** | Hides Wi-Fi, battery, hotspot, location and other icons ColorOS has no switch for |

### Sound

| Feature | What it does |
|---|---|
| **Sound for each app** | Plays each app on the output you pick, with a volume slider for each device |
| **Pause on mute** | Pauses your music or video when the volume hits zero |

**Storage and backup**, in the app's settings, saves your settings, charging history and wrong PIN log in one file and brings them back. It also shows what takes up space, and can reset the app. Android's **Clear data** button for this app opens the same page.

You can also add a Control Center tile and hide the app icon.

## Permissions

The background checks are **Tell me about new versions** in the app's settings and **Update lists daily** in Tracker-free links.

<table>
  <tr><th>Permission</th><th>What it's for</th><th>If you don't need it</th></tr>
  <tr><td><b>Internet</b></td><td>New versions and tracker lists. Nothing about you is uploaded</td><td rowspan="2">Turn off the background checks</td></tr>
  <tr><td><b>View network connections</b>, <b>Run at startup</b></td><td>Running the background checks while you're online, also after a restart</td></tr>
  <tr><td><b>Notifications</b></td><td>Telling you about a new version, and the Caffeine live alert</td><td>Don't allow it</td></tr>
  <tr><td><b>Live alerts</b></td><td>Showing the Caffeine countdown in the status bar</td><td>Leave it off; it stays a normal notification</td></tr>
  <tr><td><b>Install unknown apps</b>, <b>Update without asking</b></td><td>Installing a new version from inside the app</td><td>Download it from GitHub Releases</td></tr>
  <tr><td><b>Root access</b> (optional)</td><td>Restarting your phone or System UI for you</td><td>Restart it yourself</td></tr>
</table>

## Good to know

- **Use at your own risk.** There is no warranty, and I'm not responsible for bootloops, data loss, missed notifications or other problems. Keep a way to turn the module off, such as ADB or recovery.
- **Safe mode:** if System UI or your phone keeps crashing, the app pauses its own features in case they're the cause. If something else is behind it, the crashes may carry on.
- **Other phones:** some features may not work on yours. The app tries to spot and mark those, but it can miss some.
- **Privacy:** your settings and activity stay on your phone. An app allowed to read the clipboard sees everything you copy, so pick only ones you trust.

This is an unofficial project, not affiliated with OPPO or OnePlus. ColorOS is a trademark of OPPO.

## Support

Questions, bugs or ideas? Join the [Telegram group](https://realczy.t.me). My portfolio is at [a.devh.in](https://a.devh.in).
