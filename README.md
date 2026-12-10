# DigitalClock — Custom Android Alarm & Event Clock

A personalized Android clock and alarm application built with **Kotlin** and **Jetpack Compose**, featuring a circular digital display, custom background image support, quick alarms, and scheduled events with notes and independent audio tracks.

## Features

- **Circular Digital Clock Face:** Real-time `HH:mm:ss` display with full date readout and screen-keep-on mode while active.
- **Custom Background Image:** Pick any photo from your device gallery as the clock background with an automatic dark scrim for clear readability.
- **Quick Standalone Alarm:** Set an instant time alarm with either the default system alarm sound or a custom audio track.
- **Upcoming Events with Notes & Independent Music:** Create separate scheduled events, each with its own title, reminder note, trigger time, enable/disable toggle, and dedicated music track.
- **Direct APK Installation:** Includes `MyAlarmClock.apk` in the repository root for quick installation on Android devices.

## Tech Stack

- **Language:** Kotlin
- **UI Framework:** Jetpack Compose (Material 3 + Material Icons Extended)
- **Media & System APIs:** Android `MediaPlayer`, `RingtoneManager`, `TimePickerDialog`, and `ActivityResultContracts`
- **Build System:** Gradle (Kotlin DSL)

## Installation (APK)

1. Download **`MyAlarmClock.apk`** from the repository files.
2. Open the `.apk` file on your Android phone.
3. If prompted, enable **Install from unknown sources** for your browser or file manager, then tap **Install**.

## Building from Source

1. Clone the repository:
   ```bash
   git clone [https://github.com/Moswettta/DigitalClock.git](https://github.com/Moswettta/DigitalClock.git)
   
