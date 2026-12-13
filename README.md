# Nothing Battery Monitor

<p align="center">
  <strong>Android Battery Diagnostics & Device Monitoring</strong>
</p>

<p align="center">
  A lightweight Android application for monitoring battery behaviour, analyzing app usage, and understanding device battery statistics.
</p>

<p align="center">
  ![Platform](https://img.shields.io/badge/Platform-Android-green)
  ![Language](https://img.shields.io/badge/Language-Kotlin-purple)
  ![UI](https://img.shields.io/badge/UI-Jetpack%20Compose-blue)
  ![License](https://img.shields.io/badge/License-MIT-yellow)
</p>

## Overview

Nothing Battery Monitor is a personal Android utility developed for monitoring battery performance and understanding device activity.

The application provides battery diagnostics, historical readings, app foreground usage statistics, and battery health information based on data exposed by Android.

It aims to provide transparent measurements without inventing unavailable battery statistics.

## Features

### 1. Battery Monitoring
- Real-time battery percentage.
- Battery temperature monitoring.
- Battery voltage monitoring.
- Charging and discharging status.
- Remaining charge information.
- Battery cycle count when available.

### 2. Battery History & Analytics
- Historical battery readings.
- Charging and discharging history.
- Average charging and discharge rate calculations when sufficient data is available.
- Daily battery comparisons.
- Temperature history.
- CSV export.

### 3. Battery Health Diagnostics
- Device-reported battery health status.
- Battery cycle count.
- Remaining charge capacity.
- Manual design-capacity input.
- Full-charge capacity estimation when sufficient readings are available.
- Confidence and availability indicators.

**Important:** Android does not expose every battery-health metric through public APIs. Battery health percentages and capacity estimates are therefore shown only when the required data is available. User-provided values are distinguished from measured values.

### 4. Application Usage Monitoring
- Per-app foreground usage.
- Screen-time statistics.
- Last 24-hour usage.
- Last 7-day usage.
- Highest foreground usage applications.
- Usage diagnostics.

**Note:** Foreground usage time is not equivalent to battery consumption. Actual per-app battery consumption should be checked through Android's system battery usage interface.

## Screenshots

### Battery Health
<img width="690" height="1536" alt="image" src="https://github.com/user-attachments/assets/69acbcf1-86ba-4ac6-bc86-7cf7a18c3e1c" />


### App Usage
<img width="690" height="1536" alt="image" src="https://github.com/user-attachments/assets/d1686f69-ba80-4f23-8f1a-55d12d0604ed" />


### Battery History
<img width="1084" height="2409" alt="image" src="https://github.com/user-attachments/assets/2bab4a83-fae0-4a2a-851e-0096a9780e92" />


## Technology Stack

- Kotlin
- Jetpack Compose
- Android BatteryManager API
- UsageStatsManager API
- Room Database
- Gradle

## Platform Requirements

- Android 14 or later (update this if your actual minimum SDK differs).
- No root access required.
- Android usage-access permission is required for application usage statistics.

## Installation

1. Visit the GitHub Releases section.
2. Download the latest APK.
3. Allow installation from the relevant source if Android requests it.
4. Install and launch the application.
5. Grant optional permissions required by the features you want to use.

## Privacy

This application is designed as a personal device-monitoring utility.

It uses Android system APIs to access battery information and application usage statistics. Usage access requires explicit user authorization.

No cloud account is required for the application's core functionality.

Review the source code and privacy documentation to understand exactly what information is collected and stored.

## Limitations

- Some battery-health information is unavailable through standard Android APIs.
- Battery capacity estimates require sufficient measurements.
- Application foreground time does not represent actual battery consumption.
- Background activity and per-app battery consumption are not fully exposed through standard third-party Android APIs.
- Available readings may vary depending on the Android version and device manufacturer.

## Development

This project is developed using Android Studio and Kotlin.

Contributions, suggestions, bug reports, and feature requests are welcome.

## License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.

## Disclaimer

This is an independent community project and is not affiliated with or endorsed by Nothing Technology Limited.

Built for personal device monitoring and Android development.
