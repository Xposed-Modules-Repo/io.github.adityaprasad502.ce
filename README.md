# ColorOS Enhancer

Unofficial Xposed module for ColorOS 17 (Android 17), developed and tested on OnePlus 13R.

All modules are off by default. Enable only what you need in the app.

**Download:** [Official Releases](https://github.com/Xposed-Modules-Repo/io.github.adityaprasad502.ce/releases) · [LSPosed Module Repo](https://modules.lsposed.org/module/io.github.adityaprasad502.ce)

## Requirements

- Rooted ColorOS 17 (Android 17)
- LSPosed / Vector (`libxposed` API 102)
- Enabled scopes: `com.android.systemui` and `com.oplus.notificationmanager`

## Features

- **Lock screen power:** Real-time wattage, current, temperature, and charging ETA on lock screen and AOD.
- **Battery spoof:** Scale displayed battery percentage and charging wattage in System UI.
- **Bypass charging:** Auto-enable ColorOS bypass charging at a set battery threshold.
- **PIN scrambler:** Randomizes lock screen PIN keypad digits after first unlock.
- **Clean links:** Strips tracking parameters from copied URLs offline using AdGuard TrackParam and DandelionSprout rules.
- **Shade & history:** Long-press shortcut to Notification History, exact arrival timestamps, expanded history text, and long-press copy.
- **Notification filters:** Rewrite or hide matching text, sender names, and avatars before notifications appear.
- **Audio routing & volumes:** Per-app audio output routing, per-device volume sliders, and high-res PCM preference.
- **Auto-pause on mute:** Pause playing media when volume hits 0, with optional resume when raised.
- **App controls:** Hide launcher icon anytime and add a Control Center tile to open the app directly.

## Risks & Disclaimer

- **Use at your own risk:** Provided "as is" with no warranty. I am not responsible for bootloops, data loss, missed notifications, or any issues resulting from using this module.
- Unofficial project, not affiliated with OPPO or OnePlus. ColorOS is a trademark of OPPO.
- Hooks `com.android.systemui` and `com.oplus.notificationmanager` at runtime. System updates or other ColorOS devices may behave differently or crash System UI. Keep ADB or recovery module disable available before testing.
- PIN scrambling stays inactive until first unlock after reboot (BFU) so you can still unlock normally if a hook breaks.
- Battery spoofing only changes UI numbers; hardware charging limits and thermal protection are untouched. Bypass charging will not auto-trigger above the system charge limit.

## Support

For bug reports, feature requests, or general discussion, join the Telegram group:
- Telegram group: [realczy.t.me](https://realczy.t.me)
- Website: [a.devh.in](https://a.devh.in)
