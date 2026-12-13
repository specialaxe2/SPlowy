<p align="center">
  <img src="media/logo.png" alt="SPlowy logo: a green play symbol on a dark rounded tile" width="140">
</p>

<h1 align="center">SPlowy</h1>

<p align="center">
  <strong>Your own music, played the way you want it.</strong><br>
  Free to use. No account. No subscription. Your files stay where they are.
</p>

<p align="center">
  <a href="https://github.com/specialaxe2/SPlowy-Downloads/releases"><img alt="Download for Windows" src="https://img.shields.io/badge/download-Windows%20PC-2ea44f?style=for-the-badge&logo=windows&logoColor=white"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20PC%20only-555?style=for-the-badge">
  <img alt="Version" src="https://img.shields.io/badge/version-0.1.0%20(build%206)-555?style=for-the-badge">
</p>

---

## Welcome to SPlowy 👋

SPlowy is a music player for the music you already own. You show it a folder, or
a few files. It reads what is inside them and builds a library you can browse,
search and play.

That is the whole idea: **your music, from your disk, without a cloud, an
account or a subscription.**

> **SPlowy is currently available exclusively for Windows PC.** There is no
> Android, iOS, macOS or Linux version, and none is announced.

<img src="media/screenshots/home.png" alt="The SPlowy Home tab: All Playlists, All Albums and Run That Back rows, with the Now Playing panel on the right and the playback bar along the bottom" width="900">

*Home: your playlists, your albums and the songs you played last, one click
from the player.*

### Three things SPlowy promises

1. **Your files stay yours.** SPlowy does not copy, move, rename, rewrite or
   delete your music. It points at it.
2. **It works offline.** No login, no telemetry. The one online feature —
   track identification — is off until you turn it on.
3. **It tells the truth.** Anything the Windows build cannot do is shown as
   unavailable, with the reason, instead of as a button that fails.

## What makes SPlowy useful?

* **It respects your collection.** No import step, no "managed library"
  folder, no duplicates of your music on another drive.
* **It is quick to search.** Title, artist, album and genre, matched as you type
  and ignoring case and accents.
* **It plays albums properly.** Gapless playback and crossfade are built in,
  with fade lengths from 1 to 12 seconds.
* **It lets you shape the sound.** A 20-band AIMP-style equalizer with 25
  presets and a preamp, applied to the track that is already playing.
* **It groups music your way.** Playlists and your own albums are yours to
  name, describe and illustrate — not dictated by file tags.
* **It stays quiet.** No ads, no upsell, no background service, no auto-update
  that changes things under you.

## Explore SPlowy's features

### 🎵 Playback

Play, pause and seek. Shuffle and repeat. A queue you can reorder. Gapless
playback and crossfade for albums that should flow. A 20-band equalizer. A
compact playback bar on every screen, and a fullscreen player with large
artwork and the queue beside it.

→ [Playback in the user manual](USER_MANUAL.md#8-playing-music) ·
[Gapless and crossfade](USER_MANUAL.md#13-gapless-playback-and-crossfade) ·
[Equalizer](USER_MANUAL.md#14-the-equalizer) ·
[Fullscreen player](USER_MANUAL.md#15-the-fullscreen-player)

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
[Playlists](USER_MANUAL.md#10-playlists) ·
[Albums](USER_MANUAL.md#11-albums)

### ⌨️ Keyboard shortcuts

Every action has a shortcut, and every shortcut can be changed. SPlowy warns you
when two actions want the same key and can reset one shortcut or all of them.

→ [Full shortcut reference](KEYBOARD_SHORTCUTS.md) ·
[Shortcuts in the manual](USER_MANUAL.md#18-keyboard-shortcuts)

## See SPlowy in action

<img src="media/screenshots/library.png" alt="The SPlowy Library tab on the Sources view, listing music folders and single tracks with their track counts and scan times" width="900">

*Library → Sources: every folder and file SPlowy watches, with track counts and
the time of the last scan.*

<img src="media/screenshots/fullscreen-player.png" alt="The SPlowy fullscreen player: large artwork and controls on the left, the live queue on the right, with the artwork colour backdrop" width="900">

*The fullscreen player: artwork, title, transport and progress on the left, the
live queue on the right. Press **F11** to open it and **Esc** to leave.*

## Getting started

**SPlowy is currently available only for Windows PC. The first public release,
version 0.1.0 (build 6), is in final preparation.**

The official download page is:

**<https://github.com/specialaxe2/SPlowy-Downloads/releases>**

The download is one Windows installer file, `SPlowy_Setup_0.1.0_x64.exe` (about
16 MB, x64). It needs no administrator rights and installs SPlowy into your own
user account. The release is **not published yet**, so that page shows no
download until it is. This repository does not contain an installer.

| Platform | Status |
| --- | --- |
| **Windows PC (x64)** | The only platform SPlowy exists on. Installer 0.1.0 (build 6) is being prepared for release. |
| Android | Not available. Not announced. No release date. |
| iOS | Not available. Not announced. No release date. |
| macOS | Not available. Not announced. No release date. |
| Linux | Not available. Not announced. No release date. |

Please install SPlowy only from the releases page above. No other site is
official.

Once a build is published, the first five minutes look like this:

1. Install SPlowy and open it from the Start menu.
2. Go to **Library → Sources** and select **Add source**.
3. Choose your music folder, or pick a few files.
4. Open **Library → Songs** or **Home** and press play.

New to the app? Read [FIRST_STEPS.md](FIRST_STEPS.md) — a five-minute tour.

## Frequently asked questions

**Is SPlowy free?**
Yes. SPlowy is free to use and will stay free. It needs no account and no
subscription. Contributions are optional and unlock nothing.

**Is SPlowy open source?**
No. SPlowy is proprietary software. The application source is not published;
this repository holds the download, documentation and support material.

**Does SPlowy copy or change my music?**
No. It references your files in place and never writes to them. Tags are read
only.

**Which files can it play?**
`mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus` and `wav`.

**Does it work without internet?**
Yes. It installs, scans and plays offline. Only the optional online
identification contacts the network.

**Can it keep playing when I close the window?**
No. Closing the window ends playback. Background playback and the Windows media
keys are not supported in this version.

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
| [FIRST_STEPS.md](FIRST_STEPS.md) | A five-minute tour for a brand-new user |
| [USER_MANUAL.md](USER_MANUAL.md) | Every screen, feature and setting, step by step |
| [FEATURES.md](FEATURES.md) | What each feature is, why it helps and how to use it |
| [INSTALLATION.md](INSTALLATION.md) | How to install, update and uninstall on Windows |
| [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md) | Every default shortcut and how to change it |
| [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md) | Windows version, hardware and disk use |
| [TROUBLESHOOTING.md](TROUBLESHOOTING.md) | Common problems and their fixes |
| [FAQ.md](FAQ.md) | Short answers to common questions |
| [RELEASES.md](RELEASES.md) | Release information and version numbers |
| [PRIVACY.md](PRIVACY.md) | What stays on your PC, and the optional network use |
| [SUPPORT.md](SUPPORT.md) | Where to ask for help and how to contribute |

## Privacy in one line

Your files, your library database and your artwork cache stay on your PC.
Nothing is uploaded. The only network requests are the optional MusicBrainz
lookups you turn on yourself. See [PRIVACY.md](PRIVACY.md).

## Project status

SPlowy is a private, actively developed project. Version 0.1.0 (build 6) is the
current build on the development machine.

* The first release, version 0.1.0 (build 6), is in **final preparation**. It is
  not published yet.
* There is **no update schedule.** The project does not promise regular
  releases, and this page will not pretend otherwise.
* The application source code is **not** published. This repository holds the
  download, documentation and support material only.

---

<p align="center">
  <sub>SPlowy is proprietary software. See <a href="LICENSE">LICENSE</a>.</sub>
</p>
