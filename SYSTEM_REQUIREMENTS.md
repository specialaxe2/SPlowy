# SPlowy — system requirements

SPlowy is available for **Windows PC** and **Android**.

It is not available for iPhone, iPad, macOS, Linux, ChromeOS or the web, and
none of those is announced.

## Supported platforms

| Item | Windows PC | Android |
| --- | --- | --- |
| Operating system | **Windows 10 version 2004 (build 19041) or later**, or **Windows 11** | **Android 7.0 (API 24) or later** |
| Processor | **x64** (64-bit Intel or AMD). ARM64 is not supported. | **arm64-v8a** (almost all phones since about 2017), **armeabi-v7a** (older 32-bit phones) or **x86_64** (mostly emulators). The universal APK works on all three. |
| Download | `SPlowy_0.3.0.8_x64.msix`, 19.5 MB (needs the SPlowy Development certificate trusted once), or `SPlowy_Setup_0.3.0_x64.exe`, 15.2 MB | APK: about 30.4 MB for arm64-v8a, 28.3 MB for armeabi-v7a, 87.6 MB for universal |
| Display | 1280 × 720 or larger recommended. The window adapts between a compact and a wide layout. | Any phone or tablet screen; the app adapts to the screen size. |
| Free disk space | A small amount for the app (tens of MB) plus room for the artwork cache | About 40 MB for the app plus room for the artwork cache |
| Audio output | Any Windows audio output device | The device speaker, headphones, Bluetooth or USB audio output |
| Background playback | No. Closing the window stops playback. | Yes. Playback continues off-screen with a media notification. |
| Media keys | No | Yes: headphone and Bluetooth media buttons, lock-screen and notification controls |
| Keyboard shortcuts | Yes, all remappable | No; Android uses touch controls and system media buttons |

SPlowy for Windows is built as a Windows desktop application and uses the
Windows universal C runtime that ships with the supported Windows versions.
SPlowy for Android installs as a single APK and needs no separate runtime.

## Not supported

* Windows 10 versions older than 2004 (build 19041).
* Windows 8.1, Windows 8, Windows 7 and older.
* 32-bit Windows.
* Windows on ARM.
* Windows Server editions (untested).
* Android versions older than 7.0 (API 24).
* iPhone, iPad, iOS, macOS, Linux, ChromeOS and any web browser.
* Virtual machines without working audio output (untested).

SPlowy may start on some untested configurations, but no support is offered for
them.

## Music files

SPlowy recognises these extensions on both Windows and Android:

`mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus`, `wav`

Notes:

* `.aac` files are scanned and can play, but their tags are not read. They stay
  untagged until the format is supported.
* On Windows, uncompressed and lossless formats play through the Windows audio
  engine. On Android they play through the Android audio engine.
* Files are referenced in place. SPlowy never copies them into its own storage
  and never changes them.
* On Android, music is reached through the folder or files you pick in the
  Android file picker (Storage Access Framework). Android requires this for
  music in shared storage on Android 10 and later. Android MediaStore scanning
  is not used.

## Disk use

SPlowy keeps three things on disk:

| Data | Windows | Android | Typical size |
| --- | --- | --- | --- |
| Library database | `Documents\slowy.sqlite` | App private storage | A few MB for thousands of tracks |
| Artwork cache | `Documents\SPlowy\artwork\` | App private storage | Roughly 100–500 KB per distinct cover |
| Application files | Installed by the Windows app package (MSIX) | Installed by the APK (about 40 MB) | Tens of MB |

Your music files are not part of this total. SPlowy does not count, duplicate or
move them.

## Network

An internet connection is **not required**. SPlowy installs, scans, sorts and
plays music with the network disconnected.

A connection is used only when you turn on **Identify tracks online** in
Settings. That feature contacts MusicBrainz and the Cover Art Archive. See
[PRIVACY.md](PRIVACY.md).

On Android, the app requests the `INTERNET` permission for this optional
feature, and a foreground-service permission so playback can continue off-screen.
It does not request storage, location, contacts or microphone permission.

## Related documents

* [INSTALLATION.md](INSTALLATION.md)
* [FEATURES.md](FEATURES.md)
* [TROUBLESHOOTING.md](TROUBLESHOOTING.md)
