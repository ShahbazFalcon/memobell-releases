# MemoBell — Releases

Release distribution and monitor repository for **MemoBell**, a Flutter app that stores notes and reminders in one place and rings loud alarms for scheduled reminders.

> **Source-free release repo:** This repository intentionally hosts only release metadata and compiled Android APK assets via [GitHub Releases](https://github.com/ShahbazFalcon/memobell-releases/releases).

## Latest Release

| Field | Value |
| --- | --- |
| **Version** | [`v1.0.0`](https://github.com/ShahbazFalcon/memobell-releases/releases/tag/v1.0.0) |
| **APK Asset** | [`MemoBell-release.apk`](https://github.com/ShahbazFalcon/memobell-releases/raw/v1.0.0/releases/v1.0.0/MemoBell-release.apk) (55.1 MB / 52.58 MiB) |
| **Checksums** | [`SHA256SUMS.txt`](https://github.com/ShahbazFalcon/memobell-releases/blob/v1.0.0/releases/v1.0.0/SHA256SUMS.txt) |
| **SHA-256** | `31e80fc12bd5f74b36d04b43dad81450e3a666e8ec1c5668d8111b5f051b7d08` |
| **Signing** | Debug-signed release build (sideloadable for testing) |
| **Android `compileSdk`** | `37` |

## Release History

- **`v1.0.0`** — Initial Android release:
  - Unified Notes & Reminders workspace with instant conversion between Note and Reminder
  - Exact scheduled alarms (`exactAllowWhileIdle`), full-screen alarm wake, looping custom `alarm_chime.wav` (`FLAG_INSISTENT` + `keep.xml` protected), vibration, and `Snooze 5m` / `Dismiss` notification actions
  - Repeating schedules (`Once`, `Daily`, `Weekdays`, `Weekly`)
  - Animated in-app ringing screen with `5m` / `10m` / `15m` snooze buttons
  - Pinned section, color-coded cards, `#tags`, search, filters, undo delete, and Material 3 light/dark themes

## Android Installation & Quick Test

1. Download `MemoBell-release.apk` from the [Latest Release](https://github.com/ShahbazFalcon/memobell-releases/releases/latest).
2. Install the APK on your Android device (allow installing from your browser/file manager if prompted).
3. On first launch, allow **Notifications**, **Alarms & reminders (exact alarms)**, and **Full-screen intents**.
4. Tap **+** → **New Reminder Alarm**, tap **+1 min**, keep **Ring alarm loudly** enabled, and tap **Save** (or tap **Test alarm screen** in the editor for an immediate preview).
