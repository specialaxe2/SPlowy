# SPlowy — system requirements

**SPlowy is currently available exclusively for Windows PC.**

There is no Android, iOS, macOS or Linux version. No other platform is
supported, planned for a stated release, or available for download.

## Supported platform

| Item | Requirement |
| --- | --- |
| Operating system | **Windows 10 version 2004 (build 19041) or later**, or **Windows 11** |
| Architecture | **x64** (64-bit Intel or AMD). ARM64 is not supported. |
| Graphics | Any GPU that supports DirectX 11 or later, with current drivers |
| Display | 1280 × 720 or larger. The window adapts between a compact and a wide layout. |
| Memory | 4 GB RAM or more recommended |
| Free disk space | A small amount for the app (tens of MB) plus room for the artwork cache |
| Audio output | Any Windows audio output device |

SPlowy is built as a Windows desktop application. It uses the Windows universal
C runtime that ships with the supported Windows versions, so no separate
runtime, framework or database engine is needed.

## Not supported

* Windows 10 versions older than 2004 (build 19041).
* Windows 8.1, Windows 8, Windows 7 and older.
* 32-bit Windows.
* Windows on ARM.
* Windows Server editions (untested).
* Android, iOS, iPadOS, macOS, Linux, ChromeOS and any web browser.
* Virtual machines without working audio output (untested).

SPlowy may start on some untested configurations, but no support is offered for
them.

## Music files

SPlowy recognises these extensions:

`mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus`, `wav`

Notes:

* `.aac` files are scanned and can play, but their tags are not read. They stay
  untagged until the format is supported.
* Uncompressed and lossless formats play through the Windows audio engine.
* Files on a local disk, an external USB drive or a network share are referenced
  in place. SPlowy never copies them into its own storage.

## Disk use

SPlowy keeps three things on disk:

| Data | Default location | Typical size |
| --- | --- | --- |
| Library database | `Documents\slowy.sqlite` | A few MB for thousands of tracks |
| Artwork cache | `Documents\SPlowy\artwork\` | Roughly 100–500 KB per distinct cover |
| Application files | Installed by the Windows installer | Tens of MB |

Your music files are not part of this total. SPlowy does not count, duplicate or
move them.

## Network

An internet connection is **not required**. SPlowy installs, scans, sorts and
plays music with the network disconnected.

A connection is used only when you turn on **Identify tracks online** in
Settings. That feature contacts MusicBrainz and the Cover Art Archive. See
[PRIVACY.md](PRIVACY.md).

## Related documents

* [INSTALLATION.md](INSTALLATION.md)
* [FEATURES.md](FEATURES.md)
* [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
