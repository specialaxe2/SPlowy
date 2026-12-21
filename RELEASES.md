# SPlowy — release information

SPlowy is available for **Windows PC** and **Android**.

The official downloads are on the releases page:

**<https://github.com/specialaxe2/SPlowy-Downloads/releases>**

## Current publicly available releases

| Platform | Release | Version | Download |
| --- | --- | --- | --- |
| Windows PC (x64) | [v0.1.0](https://github.com/specialaxe2/SPlowy-Downloads/releases/tag/v0.1.0) | 0.1.0 (build 6) | `SPlowy_Setup_0.1.0_x64.exe` |
| Android | [v0.2.0-android](https://github.com/specialaxe2/SPlowy-Downloads/releases/tag/v0.2.0-android) | 0.2.0 (build 7) | `SPlowy_0.2.0_android-arm64-v8a.apk`, `SPlowy_0.2.0_android-armeabi-v7a.apk`, `SPlowy_0.2.0_android-universal.apk` |

This repository contains documentation and support material only. It does not
contain a build; the files are attached to the releases page.

## Windows release v0.1.0

| Item | Value |
| --- | --- |
| Version | 0.1.0 (build 6) |
| Platform | Windows PC x64 |
| File | `SPlowy_Setup_0.1.0_x64.exe` |
| Size | 16,655,277 bytes (about 16 MB) |
| SHA-256 | `3C98DC01BB2375BFE6FF92E43EA72F60A5A52F7EC71A42465E0EB3E2FC15D2B6` |
| Signing | Unsigned installer |
| Download | <https://github.com/specialaxe2/SPlowy-Downloads/releases/download/v0.1.0/SPlowy_Setup_0.1.0_x64.exe> |

The Windows release stays available and unchanged when newer releases are
published.

## Android release v0.2.0-android

| Item | Value |
| --- | --- |
| Version | 0.2.0 (build 7) |
| Application ID | `com.specialaxe2.slowy` |
| Platform | Android 7.0 (API 24) or later |
| Target SDK | 36 |
| File (recommended, arm64-v8a) | `SPlowy_0.2.0_android-arm64-v8a.apk` |
| Size (arm64-v8a) | 31,640,138 bytes (31.6 MB) |
| SHA-256 (arm64-v8a) | `b0f01d0be9c574246016fdea5a342e14ad0c7ebd3f83e7e85690cd828f9d3c89` |
| File (older 32-bit devices, armeabi-v7a) | `SPlowy_0.2.0_android-armeabi-v7a.apk` |
| Size (armeabi-v7a) | 29,409,684 bytes (29.4 MB) |
| SHA-256 (armeabi-v7a) | `8f99307f2bcb6441e73c374fbb1e9c4f6debb5c43e92bbc267771eb2bf53b23c` |
| File (all devices, universal) | `SPlowy_0.2.0_android-universal.apk` |
| Size (universal) | 91,124,735 bytes (91.1 MB) |
| SHA-256 (universal) | `8045fcdd131454bc3864c5fd003d2693aae9ab9efd2a0c23fb058d682a9f4042` |
| Build date | 2026-12-20 19:46-19:50 (local build machine time) |
| Signing | Self-signed development key |
| Download page | <https://github.com/specialaxe2/SPlowy-Downloads/releases/tag/v0.2.0-android> |

Which file to choose: use the **arm64-v8a** APK on almost every Android phone.
Use **armeabi-v7a** on older 32-bit phones. Use the **universal** APK if you do
not know your device type or use an emulator. See
[INSTALLATION.md](INSTALLATION.md#android-installation).

## Version numbering

SPlowy uses `major.minor.patch+build`. The version in the app's **Settings →
About** is shown as `0.2.0 (build 7)` on Android and `0.1.0 (build 6)` on
Windows. Windows and Android are released separately.

## Release history

| Date | Platform | Tag | Version | Notes |
| --- | --- | --- | --- | --- |
| 2026-12-13 | Windows PC (x64) | `v0.1.0` | 0.1.0 (build 6) | First public Windows release |
| 2026-12-21 | Android | `v0.2.0-android` | 0.2.0 (build 7) | First public Android release |

## No schedule

There is **no release schedule** and no promised cadence. This project does not
promise regular updates, monthly builds, or a date for the next version. Release
notes describe what changed in a build that exists; they do not forecast.

## Platforms

| Platform | Status |
| --- | --- |
| Windows PC (x64) | Public, v0.1.0 (build 6) |
| Android | Public, v0.2.0 (build 7) |
| iPhone, iPad, iOS | Not available, not announced, no release date |
| macOS | Not available, not announced, no release date |
| Linux | Not available, not announced, no release date |

## Related documents

* [INSTALLATION.md](INSTALLATION.md)
* [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md)
* [FAQ.md](FAQ.md)
