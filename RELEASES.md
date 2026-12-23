# SPlowy — release information

SPlowy is available for **Windows PC** and **Android**.

The official downloads are on the releases page:

**<https://github.com/specialaxe2/SPlowy-Downloads/releases>**

## Current publicly available releases

| Platform | Release | Version | Download |
| --- | --- | --- | --- |
| Windows PC (x64) | [v0.2.0-windows](https://github.com/specialaxe2/SPlowy-Downloads/releases/tag/v0.2.0-windows) | 0.2.0 (build 7) | `SPlowy_0.2.0.7_x64.msix` |
| Windows PC (x64), previous | [v0.1.0](https://github.com/specialaxe2/SPlowy-Downloads/releases/tag/v0.1.0) | 0.1.0 (build 6) | `SPlowy_Setup_0.1.0_x64.exe` |
| Android | [v0.2.0-android](https://github.com/specialaxe2/SPlowy-Downloads/releases/tag/v0.2.0-android) | 0.2.0 (build 7) | `SPlowy_0.2.0_android-arm64-v8a.apk`, `SPlowy_0.2.0_android-armeabi-v7a.apk`, `SPlowy_0.2.0_android-universal.apk` |

This repository contains documentation and support material only. It does not
contain a build; the files are attached to the releases page.

## Windows release v0.2.0-windows

| Item | Value |
| --- | --- |
| Version | 0.2.0 (build 7) |
| Platform | Windows PC x64 (Windows 10 version 2004 or later, or Windows 11) |
| Package | MSIX app package |
| File | `SPlowy_0.2.0.7_x64.msix` |
| Size | 20,148,274 bytes (19.2 MB) |
| SHA-256 | `07e20733b11d1d264eca64542d6c4953888f3470905ec8ea2a9f46ef919807c1` |
| Package identity | `SPlowy.Desktop` |
| Package version | `0.2.0.7` |
| Publisher | `CN=SPlowy Development` |
| Signing | Signed with the self-signed SPlowy Development code-signing certificate |
| Release tag | `v0.2.0-windows` |
| Download | <https://github.com/specialaxe2/SPlowy-Downloads/releases/download/v0.2.0-windows/SPlowy_0.2.0.7_x64.msix> |

### What is new in this Windows release

* **Manual metadata editor.** A playlist row now has a three-dot menu with
  **Edit metadata** and **Remove from playlist**. **Edit metadata** opens an
  editor for the song's title, artist, genre and cover art.
* **Changes are saved into the audio file.** SPlowy writes the new values into
  the file itself, not only into its library database. The audio is not
  re-encoded and unrelated tags are kept.
* **Supported file types for editing:** MP3 (ID3v2.3 and ID3v2.4), FLAC,
  M4A/M4B and WAV. Cover art must be a JPG or PNG image up to 8 MB.
* **Unsupported files show a clear message.** OGG, OGA, Opus, AAC and MP3 files
  that use the old ID3v2.2 tag format cannot be edited. SPlowy tells you before
  you save.
* **The library updates everywhere.** Search, genres, artists, albums, the
  queue and the artwork show the new values at once.
* **Remove from playlist stays safe.** It removes the song from the playlist
  only. The audio file is not deleted.

### How to install this Windows release

1. Download `SPlowy_0.2.0.7_x64.msix` and compare its SHA-256 with the value
   above.
2. The package is signed with the self-signed **SPlowy Development**
   certificate. Windows must trust that certificate before it installs the
   package. An administrator must add the public `SPlowy-Development.cer` to
   **LocalMachine\\TrustedPeople** once on the PC. The certificate file is not
   attached to this release.
3. Double-click the `.msix`, or run `Add-AppxPackage -Path SPlowy_0.2.0.7_x64.msix`.
4. Start **SPlowy** from the Start menu.

The package has the identity `SPlowy.Desktop`, so a later release with a higher
version installs as an update in place. The library database
(`Documents\\slowy.sqlite`), the artwork cache (`Documents\\SPlowy\\artwork\\`) and
your music files are not touched by an install, an update or an uninstall.
See [INSTALLATION.md](INSTALLATION.md#windows-installation).

## Windows release v0.1.0 (previous)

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
About** is shown as `0.2.0 (build 7)` on Windows and Android. Windows and
Android are released separately. The Windows MSIX package version adds the
build number as the fourth number: `0.2.0+7` becomes `0.2.0.7`.

## Release history

| Date | Platform | Tag | Version | Notes |
| --- | --- | --- | --- | --- |
| 2026-12-13 | Windows PC (x64) | `v0.1.0` | 0.1.0 (build 6) | First public Windows release |
| 2026-12-21 | Android | `v0.2.0-android` | 0.2.0 (build 7) | First public Android release |
| 2026-12-23 | Windows PC (x64) | `v0.2.0-windows` | 0.2.0 (build 7) | Manual metadata editor; signed MSIX package |

## No schedule

There is **no release schedule** and no promised cadence. This project does not
promise regular updates, monthly builds, or a date for the next version. Release
notes describe what changed in a build that exists; they do not forecast.

## Platforms

| Platform | Status |
| --- | --- |
| Windows PC (x64) | Public, v0.2.0-windows (build 7); v0.1.0 installer still available |
| Android | Public, v0.2.0 (build 7) |
| iPhone, iPad, iOS | Not available, not announced, no release date |
| macOS | Not available, not announced, no release date |
| Linux | Not available, not announced, no release date |

## Related documents

* [INSTALLATION.md](INSTALLATION.md)
* [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md)
* [FAQ.md](FAQ.md)
