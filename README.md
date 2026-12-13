<p align="center">
  <img src="media/logo.png" alt="SPlowy logo: a green play symbol on a dark rounded tile" width="140">
</p>

<h1 align="center">SPlowy</h1>

<p align="center">
  <strong>A local-first music player for Windows PC.</strong><br>
  Your music stays where it is. SPlowy only points at it.
</p>

<p align="center">
  <a href="https://github.com/specialaxe2/SPlowy-Downloads/releases"><img alt="Download for Windows" src="https://img.shields.io/badge/download-Windows%20PC-2ea44f?style=for-the-badge&logo=windows&logoColor=white"></a>
  <img alt="Platform" src="https://img.shields.io/badge/platform-Windows%20PC%20only-555?style=for-the-badge">
  <img alt="Version" src="https://img.shields.io/badge/version-0.1.0%20(build%206)-555?style=for-the-badge">
</p>

---

## Download

**SPlowy is currently available only for Windows PC. The first public download is being prepared.**

The official download page is:

**<https://github.com/specialaxe2/SPlowy-Downloads/releases>**

When a Windows installer is ready for public use, it will appear on that page.
Until then, no public build exists. This repository does not contain an
installer, and it does not link to one.

| Platform | Status |
| --- | --- |
| **Windows PC (x64)** | The only platform SPlowy exists on. Public download in preparation. |
| Android | Not available. Not announced. No release date. |
| iOS | Not available. Not announced. No release date. |
| macOS | Not available. Not announced. No release date. |
| Linux | Not available. Not announced. No release date. |

Please do not install SPlowy from any other site. Only this GitHub account and
this releases page are official.

## What SPlowy is

SPlowy is a desktop music player that builds a library from the music files you
already own. You choose a folder (or one or more files). SPlowy reads the files,
indexes them and plays them in place.

* It **does not copy, move, rename or delete your music.**
* It **does not need an account.**
* It **does not send telemetry.**
* It **works offline.** Online identification is optional and off by default.

Everything the app knows lives in a local SQLite database on your PC.

## Main features

These features are implemented in the current Windows build:

* **Library sources** — add a music folder, pick one or more files, or type a
  path. Sources can be disabled or removed without touching the files.
* **Incremental scan** — new files are added, changed files are re-read, deleted
  files are marked missing, and a restored file is relinked in place.
* **Embedded tags** — Title, Artist, Album and Genre are read from MP3, FLAC,
  M4A/M4B, OGG, Opus and WAV files.
* **Embedded cover art** — the front cover inside a file is cached on disk and
  shown throughout the app.
* **Playback** — queue, play/pause, seek, volume, next/previous, shuffle and
  repeat off/one/all.
* **Gapless playback and crossfade** — both are available on Windows, with
  crossfade lengths from Off to 12 seconds.
* **20-band equalizer** — AIMP presets, a preamp and manual bands, applied to
  the audio while it plays.
* **Search and sort** — search across Title, Artist, Album and Genre; sort by
  Title, Artist, Album, Genre or Recently added; filter by genre.
* **Playlists** — create, rename, describe, give artwork, add and remove songs,
  and play a playlist as the queue.
* **Albums** — your own collections, separate from tags, with their own name,
  artwork and track list.
* **Fullscreen player** — large artwork, the live queue and a blurred or
  colour-derived backdrop.
* **Keyboard control** — a full shortcut set that you can change, with conflict
  detection and a one-click reset.
* **Themes** — dark by default, nine accent palettes, optional system theme.

SPlowy does **not** have a mobile app, a web player, cloud sync or a store. It
does not support background playback or Windows media keys, and it says so in
Settings instead of hiding it. See [FEATURES.md](FEATURES.md) for the full and
honest list, including what is missing.

## Documentation

| Document | What it covers |
| --- | --- |
| [INSTALLATION.md](INSTALLATION.md) | How to install, update and uninstall on Windows |
| [USER_MANUAL.md](USER_MANUAL.md) | The complete guide to every screen and setting |
| [FEATURES.md](FEATURES.md) | What works today, and what does not |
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

SPlowy is an actively developed private project. Version 0.1.0 (build 6) is the
current build on the development machine.

* There is **no public release yet.** The first Windows download is being
  prepared.
* There is **no update schedule.** The project does not promise regular
  releases, and this page will not pretend otherwise.
* The application source code is **not** published. This repository holds the
  download, documentation and support material only.

## Support the project

SPlowy needs no account and no subscription. If you want to help, the most
useful things cost nothing:

* Report a clear problem in [Issues](../../issues).
* Suggest a feature you actually need, and say what you do today without it.
* Tell other people about SPlowy if it works for you.

Voluntary contributions are welcome once a payment method is published here.
They are **voluntary**: they buy no features, no priority support and no
influence over the roadmap. There is no subscription, and nothing is
tax-deductible. No payment page exists yet; this file will name it when it does.

## Licence and ownership

SPlowy is a private, proprietary application. **SPlowy is not open source.** The
application's source code is not distributed. This repository's text, logo and
screenshots are © specialaxe2, all rights reserved, and are published so that
users can read the documentation and download the app. See [LICENSE](LICENSE).

"SPlowy", the green play mark and the name are part of the project's branding.
Do not use them to label a modified build or to suggest that another product is
official.

---

<p align="center">
  <sub>SPlowy — Windows PC only. Made for people who keep their own music.</sub>
</p>
