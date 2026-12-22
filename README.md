# ColorOS Enhancer

Unofficial Xposed module for ColorOS 17 (Android 17), developed and tested on OnePlus 13R.

All modules are off by default. Enable only what you need in the app.

**Download:** [Official Releases](https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases) · [LSPosed Module Repo](https://modules.lsposed.org/module/io.github.adityaprasad502.ce)

![Overview of the features](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/main/images/overview.jpg)
![Battery health and bypass charging](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/main/images/battery.jpg)
![Shuffled PIN pad and tracker-free links](https://raw.githubusercontent.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/main/images/privacy.jpg)

## Requirements

- Rooted ColorOS 17 (Android 17)
- LSPosed / Vector (`libxposed` API 102)
- Enabled scopes: `com.android.systemui` and `com.oplus.notificationmanager`

## Features

**Battery and charging**
- **Battery health:** Alerts at a battery level or temperature, a year of charging history with graphs and monthly totals, and battery health measured from real charges and tracked over time.
- **Bypass charging:** Start ColorOS bypass charging automatically at a set battery level, when the battery gets hot, or in apps you choose. It only acts while charging and works alongside the Games app's own bypass switch.
- **Custom battery display:** Scale the displayed battery level, change the charging wattage badge, and optionally show a live decimal percentage or replay the charging animation on wake.

**Lock screen and status bar**
- **Live charging stats:** Real-time wattage, current, temperature and time remaining on the lock screen and AOD, in the order you like, with optional average and peak power. Tap it to show a short message of your choice.
- **Shuffled PIN pad:** Shuffles the lock screen PIN keypad after the first unlock.
- **Clock and date:** Show the weekday, date or your own format next to the time. Extend or remove ColorOS's 5-minute limit on seconds (5 min to 3 h, or never), synced with system settings.

**Notifications and links**
- **Notification extras:** Exact arrival times, a long-press shortcut to Notification History, full history text and hold to copy. Copy one-time codes with one tap, with optional clipboard clearing.
- **Notification word filters:** Rewrite or hide matching text, sender names and photos before notifications appear, all the time or on a schedule. Import and export them as a file.
- **Tracker-free links:** Strips tracking parameters from copied URLs offline using AdGuard TrackParam and DandelionSprout rules, including their exceptions so working links stay intact. Add your own rules, skip chosen sites, and go straight past redirect pages.

**Sound**
- **Sound for each app:** Per-app audio output, per-device volume sliders, high-resolution audio and high-volume warning bypass.
- **Pause on mute:** Pause media when volume hits 0, with optional resume when raised.

**App**
- Material 3 Expressive design that follows your wallpaper colors and light or dark mode, with small animations that show what each feature does.
- Guided setup that checks your connections and turns on a few features. Run it again anytime from Settings.
- Back up and restore all settings in one file.
- Safe mode: if System UI keeps crashing, every feature is paused so your phone stays usable.
- Settings and activity stay private to the module, so other apps can't read them.
- Update notices with what's new when a newer release is on GitHub, which you can put off or skip. The app checks at most twice a day while you use it.
- Hide the launcher icon anytime and add a Control Center tile to open the app directly.

## Risks & Disclaimer

- **Use at your own risk:** Provided "as is" with no warranty. I am not responsible for bootloops, data loss, missed notifications, or any issues resulting from using this module.
- Unofficial project, not affiliated with OPPO or OnePlus. ColorOS is a trademark of OPPO.
- Features your phone or ColorOS version doesn't support are marked in the app and stay off. The rest keep working.
- Hooks `com.android.systemui` and `com.oplus.notificationmanager` at runtime. System updates or other ColorOS devices may behave differently or crash System UI. Keep ADB or recovery module disable available before testing.
- PIN scrambling stays inactive until first unlock after reboot (BFU) so you can still unlock normally if a hook breaks.
- Battery spoofing only changes UI numbers; hardware charging limits and thermal protection are untouched. Bypass charging only changes ColorOS's own setting, and ColorOS stops charging at its charge limit first.

## Support

For bug reports, feature requests, or general discussion, join the Telegram group:
- Telegram group: [realczy.t.me](https://realczy.t.me)
- Website: [a.devh.in](https://a.devh.in)
