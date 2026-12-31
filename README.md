<p align="center">
  <img src="media/logo.png" alt="SPlowy logo: a green play symbol on a dark rounded tile" width="140">
</p>

<h1 align="center">SPlowy</h1>

<p align="center">
  <strong>Your own music, played the way you want it.</strong><br>
  Free to use. No account. No subscription. Your files stay where they are.
</p>

<p align="center">
  <a href="https://github.com/specialaxe2/SPlowy/releases"><img alt="Download SPlowy" src="https://img.shields.io/badge/download-Windows%20%2B%20Android-2ea44f?style=for-the-badge"></a>
  <img alt="Platforms" src="https://img.shields.io/badge/platform-Windows%20PC%20%7C%20Android-555?style=for-the-badge">
  <img alt="Windows version" src="https://img.shields.io/badge/Windows-0.3.0%20(build%208)-555?style=for-the-badge">
  <img alt="Android version" src="https://img.shields.io/badge/Android-0.3.0%20(build%208)-555?style=for-the-badge">
</p>

---

## Welcome to SPlowy 👋

SPlowy is a music player for the music you already own. You show it a folder, or
a few files. It reads what is inside them and builds a library you can browse,
search and play.

That is the whole idea: **your music, from your own device, without a cloud, an
account or a subscription.**

SPlowy is available for **Windows PC** and **Android**.

> **SPlowy is not available for iPhone, iPad, macOS or Linux, and none of those
> is announced.** The downloads on this page are the only official ones.

## Download SPlowy

All downloads are on the official releases page:

**<https://github.com/specialaxe2/SPlowy/releases>**

The current release is **v0.3.0** (version 0.3.0, build 8) for Windows PC and
Android:

| Platform | Download | Size | Release |
| --- | --- | --- | --- |
| **Windows PC (x64)** — recommended | [`SPlowy_0.3.0.8_x64.msix`](https://github.com/specialaxe2/SPlowy/releases/download/v0.3.0/SPlowy_0.3.0.8_x64.msix) | 19.5 MB | [v0.3.0](https://github.com/specialaxe2/SPlowy/releases/tag/v0.3.0) |
| **Windows PC (x64)** — setup installer | [`SPlowy_Setup_0.3.0_x64.exe`](https://github.com/specialaxe2/SPlowy/releases/download/v0.3.0/SPlowy_Setup_0.3.0_x64.exe) | 15.2 MB | [v0.3.0](https://github.com/specialaxe2/SPlowy/releases/tag/v0.3.0) |
| **Android — most phones** | [`SPlowy_0.3.0_android-arm64-v8a.apk`](https://github.com/specialaxe2/SPlowy/releases/download/v0.3.0/SPlowy_0.3.0_android-arm64-v8a.apk) | 30.4 MB | [v0.3.0](https://github.com/specialaxe2/SPlowy/releases/tag/v0.3.0) |
| **Android — older 32-bit devices** | [`SPlowy_0.3.0_android-armeabi-v7a.apk`](https://github.com/specialaxe2/SPlowy/releases/download/v0.3.0/SPlowy_0.3.0_android-armeabi-v7a.apk) | 28.3 MB | [v0.3.0](https://github.com/specialaxe2/SPlowy/releases/tag/v0.3.0) |
| **Android — any device** | [`SPlowy_0.3.0_android-universal.apk`](https://github.com/specialaxe2/SPlowy/releases/download/v0.3.0/SPlowy_0.3.0_android-universal.apk) | 87.6 MB | [v0.3.0](https://github.com/specialaxe2/SPlowy/releases/tag/v0.3.0) |

The previous releases — Windows `v0.2.0-windows` and `v0.1.0`, and Android
`v0.2.0-android` — stay available on the
[releases page](https://github.com/specialaxe2/SPlowy/releases). Their files,
sizes and checksums are listed in [RELEASES.md](RELEASES.md).

### Which download should I choose?

* **On a Windows PC:** download `SPlowy_0.3.0.8_x64.msix`. It is a signed Windows app
  package. Before the first install, Windows must trust the self-signed SPlowy
  Development certificate used for the signature. The public certificate
  `SPlowy-Development.cer` is attached to the release; the trust steps are in
  [INSTALLATION.md](INSTALLATION.md#windows-installation). `SPlowy_Setup_0.3.0_x64.exe` is
  the alternative Inno Setup installer, signed with the same self-signed
  certificate. It can be installed per user without administrator rights.
* **On an Android phone or tablet:** download `SPlowy_0.3.0_android-arm64-v8a.apk`. It is the
  smaller file and works on almost every phone made since 2017. If your device
  is an older 32-bit phone, use the `armeabi-v7a` file. If you are not sure which
  one your device needs, use the `universal` file: it contains every version and
  installs everywhere, but it is a larger download.
* When you are not sure, the **universal** APK always works.

SPlowy needs **Android 7.0 (API 24) or later** on Android, and **Windows 10
version 2004 or later** on a 64-bit PC. Full details are in
[SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md).

**Android security note:** SPlowy is not distributed through Google Play, so
Android will show a warning when you install an APK from your browser or file
manager. Allow installation from that source only after you have checked that
you downloaded the file from the official releases page above and that its
SHA-256 checksum matches the release notes. Do not turn off security warnings
for other apps or files. See [INSTALLATION.md](INSTALLATION.md#android-installation)
for the steps. Version 0.3.0 uses a dedicated self-signed release key, so Android
may report a signature conflict when installing over 0.2.0; uninstall the older
version first if that happens.

## What is new in 0.3.0

* **Faster Manual Mix engine and waveform analysis.** The native limiter now uses
  a monotonic-deque sliding-window minimum (measured 3.58x faster limiter
  processing), and WAV peak extraction measured about 25–29% faster. PCM output
  remained bit-identical and there are no intentional audio-quality reductions.
* **Playlist Manual Mix (Windows only).** Build a playlist-wide mix with N−1
  saved transitions, independent outgoing fade-out and incoming fade-in
  envelopes, Linear, Equal Power and Pure Track curves, independent waveform
  positions, and 4, 8 or 16-bar viewports. Saved transitions run during normal
  playlist playback and match Preview. Manual Mix is not available on Android.
* **Database schema v10.** Older v9 databases that were missing the
  waveform-position columns are repaired automatically. Existing saved
  transitions are preserved.

See [RELEASES.md](RELEASES.md) and the release notes for the full list, checksums
and known limitations.

## Getting started

**On Windows:**

1. Install SPlowy and open it from the Start menu.
2. Go to **Library → Sources** and select **Add source**.
3. Choose your music folder, or pick a few files.
4. Open **Library → Songs** or **Home** and press play.

**On Android:**

1. Install SPlowy from the official APK and open it.
2. Go to **Library → Sources** and select **Add source**.
3. Choose **Choose a music folder** (or **Choose music files**) and pick your
   music in the Android file picker. Android asks you to allow SPlowy to read
   the folder you picked — allow it so SPlowy can scan your music.
4. Wait for the scan to finish, then open **Library → Songs** or **Home** and
   tap a song to play it.

New to the app? Read [FIRST_STEPS.md](FIRST_STEPS.md) — a five-minute tour for
both platforms.

## Three things SPlowy promises

1. **Your files stay yours.** SPlowy does not copy, move, rename or delete
   your music. It points at it. The one exception is the Windows metadata
   editor: when you choose **Edit metadata** and save, SPlowy writes the title,
   artist, genre and cover you entered into that audio file.
2. **It works offline.** No login, no telemetry. The one online feature —
   track identification — is off until you turn it on.
3. **It tells the truth.** Anything a platform cannot do is shown as
   unavailable, with the reason, instead of as a button that fails.

## What makes SPlowy useful?

* **It respects your collection.** No import step, no "managed library"
  folder, no duplicates of your music on another drive.
* **It is quick to search.** Title, artist, album and genre, matched as you type
  and ignoring case and accents.
* **It plays albums properly.** Gapless playback and crossfade are built in on
  both Windows and Android, with fade lengths from 1 to 12 seconds.
* **It lets you shape the sound.** A 20-band AIMP-style equalizer with 25
  presets and a preamp, applied to the track that is already playing. This works
  on Windows and on Android.
* **It keeps playing in the background on Android.** A media notification shows
  the current track and offers play, pause, next and previous. Audio pauses for
  calls and other apps that take over sound.
* **It respects your tags.** On Windows, a playlist row's menu has **Edit
  metadata**. You can change a song's title, artist, genre and cover art. The
  change is written into the audio file itself. MP3, FLAC, M4A/M4B and WAV are
  supported; OGG, Opus and AAC files show a clear message instead.
* **It groups music your way.** Playlists and your own albums are yours to
  name, describe and illustrate — not dictated by file tags.
* **It stays quiet.** No ads, no upsell, no auto-update that changes things
  under you.

### Windows and Android at a glance

| Area | Windows PC | Android |
| --- | --- | --- |
| Local library, search, sort and genre filter | Yes | Yes |
| Edit song metadata and cover art (written into the audio file) | Yes — MP3, FLAC, M4A/M4B, WAV | No |
| Playlists and your own albums | Yes | Yes |
| Play, pause, seek, next, previous, shuffle, repeat | Yes | Yes |
| Queue management | Yes | Yes |
| 20-band equalizer with presets and preamp | Yes | Yes |
| Crossfade (off, or 1–12 seconds) | Yes | Yes |
| Gapless playback | Yes | Yes |
| Import | Folder, files or typed path | Android file picker: folder or files (Storage Access Framework) |
| Background playback with notification and lock-screen controls | No — closing the window stops playback | Yes |
| Headphone, Bluetooth and media-button controls | No | Yes |
| Keyboard shortcuts | Yes, all remappable | Touch controls and system media buttons (shortcut page designed for Windows keyboards) |
| Fullscreen player | Yes | Uses the phone's own screen layout |

Precise feature descriptions are in [FEATURES.md](FEATURES.md). The Windows-only
shortcut list is in [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md).

## Explore SPlowy's features

### 🎵 Playback

Play, pause and seek. Shuffle and repeat. A queue you can reorder. Gapless
playback and crossfade for albums that should flow. A 20-band equalizer. A
compact playback bar on every screen, and a fullscreen player with large
artwork and the queue beside it on Windows. On Android playback continues in
the background with a media notification.

→ [Playback in the user manual](USER_MANUAL.md#8-playing-music) ·
[Gapless and crossfade](USER_MANUAL.md#13-gapless-playback-and-crossfade) ·
[Equalizer](USER_MANUAL.md#14-the-equalizer) ·
[Android playback and background audio](USER_MANUAL.md#android-playback-and-background-audio)

### 📚 Your music library

Add folder or file sources, browse every song, and build your own albums.
Search across the whole library, sort by title, artist, album, genre or when
you added a track, and filter by genre.

→ [Adding your music](USER_MANUAL.md#5-adding-your-music) ·
[Library](USER_MANUAL.md#7-library-sources-albums-songs) ·
[Your albums](USER_MANUAL.md#11-albums) ·
[Search, sort and filter](USER_MANUAL.md#12-search-sort-and-filter)

### 🎨 Personalization

Nine accent palettes, green by default, each built for light and dark. Your own
artwork for playlists and albums. A description for every playlist.

→ [Appearance settings](USER_MANUAL.md#17-settings-reference) ·
[Playlists](USER_MANUAL.md#10-playlists) · [Albums](USER_MANUAL.md#11-albums)

### ⌨️ Keyboard shortcuts (Windows)

Every action has a shortcut on Windows, and every shortcut can be changed.
SPlowy warns you when two actions want the same key and can reset one shortcut
or all of them. Android is driven by touch controls and the system media
buttons.

→ [Full shortcut reference](KEYBOARD_SHORTCUTS.md) ·
[Shortcuts in the manual](USER_MANUAL.md#18-keyboard-shortcuts)

## See SPlowy in action

<img src="media/screenshots/home.png" alt="The SPlowy Home tab: All Playlists, All Albums and Run That Back rows, with the Now Playing panel on the right and the playback bar along the bottom" width="900">

*Windows: Home shows your playlists, your albums and the songs you played last, one click from the player.*

<img src="media/screenshots/library.png" alt="The SPlowy Library tab on the Sources view, listing music folders and single tracks with their track counts and scan times" width="900">

*Windows: Library → Sources lists every folder and file SPlowy watches, with track counts and the time of the last scan.*

<img src="media/screenshots/fullscreen-player.png" alt="The SPlowy fullscreen player: large artwork and controls on the left, the live queue on the right, with the artwork colour backdrop" width="900">

*Windows: the fullscreen player shows artwork, title, transport and progress on the left, and the live queue on the right. Press **F11** to open it and **Esc** to leave.*

## Android screenshots

<img src="media/screenshots/android-library.png" alt="SPlowy for Android on a phone in landscape: the Library Songs tab with artwork and the playback bar showing E85 by Don Toliver" width="900">

*Android: Library → Songs with embedded artwork, and the playback bar with play/pause, previous, next, shuffle, repeat and the full player button.*

<img src="media/screenshots/android-settings.png" alt="SPlowy for Android Settings: the Audio section with Gapless playback on, Crossfade off, Equalizer on, volume, and the playback bar at the bottom" width="900">

*Android: Settings → Audio shows gapless playback, crossfade, the equalizer and volume. The playback bar stays visible while music plays.*

<img src="media/screenshots/android-equalizer.png" alt="SPlowy for Android equalizer page: enabled, a Full Bass curve with one band adjusted, preamp and 20 bands from 31.5 Hz to 22 kHz" width="900">

*Android: the 20-band equalizer, with presets, a preamp and per-band sliders. These are real screenshots of the Android 0.2.0 app running on an Android 12 emulator.*

<img src="media/screenshots/android-playlist.png" alt="SPlowy for Android playlist page: a playlist with two songs, E85 and No Pole, and the playback bar showing E85 playing" width="900">

*Android: a playlist with two songs, playing from the playlist.*



## Frequently asked questions

**Is SPlowy free?**
Yes. SPlowy is free to use and will stay free. It needs no account and no
subscription. Contributions are optional and unlock nothing.

**Is SPlowy open source?**
No. SPlowy is proprietary software. The application source is not published;
this repository holds the download, documentation and support material.

**Does SPlowy copy or change my music?**
No, except when you ask it to write tags. It references your files in place and
never copies or moves them. On Windows, a playlist row's three-dot menu has
**Edit metadata**. When you save changes there, SPlowy writes the new title,
artist, genre and cover into that audio file. The file is replaced safely, the
audio is not re-encoded, and all other tags are kept. On Android, SPlowy reads
the folder or files you picked with the Android file picker and keeps that
permission; it never moves or edits your files.

**Which files can it play?**
`mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus` and `wav`.

**Does it work without internet?**
Yes. It installs, scans and plays offline. Only the optional online
identification contacts the network.

**Can it keep playing when I leave the app?**
On **Android**, yes. Playback continues in the background with a media
notification and controls on the lock screen. On **Windows**, no: closing the
window ends playback. Background playback and the Windows media keys are not
supported in the Windows version.

**Is there an iPhone or Mac version?**
No. SPlowy is available for Windows PC and Android only.

More answers in [FAQ.md](FAQ.md).

## Support SPlowy 💚

SPlowy needs no account and no subscription. If you want to help, the most
useful things cost nothing:

* Report a clear problem in [Issues](../../issues).
* Suggest a feature you actually need, and say what you do today without it.
* Tell other people about SPlowy if it works for you.

Voluntary contributions are welcome. They buy no features, no priority support
and no influence over what gets built. There is no promised update schedule. See
[SUPPORT.md](SUPPORT.md).

## Documentation

| Document | What it covers |
| --- | --- |
| [FIRST_STEPS.md](FIRST_STEPS.md) | A five-minute tour for a brand-new user, on Windows and Android |
| [USER_MANUAL.md](USER_MANUAL.md) | Every screen, feature and setting, plus Android-specific behaviour |
| [FEATURES.md](FEATURES.md) | What each feature is, why it helps and how to use it |
| [INSTALLATION.md](INSTALLATION.md) | How to install, update and uninstall on Windows and Android |
| [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md) | Every default Windows shortcut and how to change it |
| [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md) | Windows and Android requirements, and disk use |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Common problems and their fixes |
| [FAQ.md](FAQ.md) | Short answers to common questions |
| [RELEASES.md](RELEASES.md) | Release information, version numbers and download checksums |
| [PRIVACY.md](PRIVACY.md) | What stays on your device, and the optional network use |
| [SUPPORT.md](SUPPORT.md) | Where to ask for help and how to contribute |

## Privacy in one line

Your files, your library database and your artwork cache stay on your device.
Nothing is uploaded. The only network requests are the optional MusicBrainz
lookups you turn on yourself. See [PRIVACY.md](PRIVACY.md).

## Project status

SPlowy is a private, actively developed project.

* **Windows:** version 0.3.0 (build 8) is the current public release. The
  previous 0.2.0-windows and 0.1.0 releases remain available on their release
  pages.
* **Android:** version 0.3.0 (build 8) is the current public release. The
  previous 0.2.0-android release remains available.
* There is **no update schedule.** The project does not promise regular
  releases, and this page will not pretend otherwise.
* The application source code is **not** published. This repository holds the
  download, documentation and support material only.

---

<p align="center">
  <sub>SPlowy is proprietary software. See <a href="LICENSE">LICENSE</a>.</sub>
</p>
