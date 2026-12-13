# SPlowy features

**SPlowy is currently available exclusively for Windows PC.**

This page lists what the current Windows build does, and what it does not do. The
two lists matter equally: SPlowy shows an unavailable feature as unavailable in
Settings instead of offering a control that fails.

Current build: **0.1.0 (build 6)**, development build. No public installer has
been published yet.

## Library and sources

### Add music the way you keep it

* Add a **folder**, one or more **files**, or type a **path**.
* Each source is referenced in place. Nothing is copied, moved or renamed.
* A source can be **disabled** without deleting it, or **removed** without
  touching a single file.
* Removing a source never deletes music, even if a delete option is requested.

### Incremental scanning

* A scan walks the source and matches files by path plus size and modified time.
* **New** files are added.
* **Changed** files are re-read, and their metadata and cover are refreshed.
* **Deleted** files are marked missing, not removed, so playlists and history
  survive a disconnected drive.
* A file that comes back is **relinked** in place, not duplicated.
* A scan can be **cancelled** from the interface.
* **Scan sources on launch** runs an incremental scan at startup and is on by
  default.
* A scan does not run in the background after the window closes.

### Metadata

* Reads **Title, Artist, Album, Genre** from embedded tags.
* Reads MP3 (ID3), FLAC, M4A/M4B, OGG, Opus and WAV (RIFF INFO) tags.
* A missing field is skipped, not filled with "Unknown Album".
* An untagged file falls back to its filename as the title.
* Reads only these four fields. Album artist, composer, year, disc and track
  number are not shown.

### Cover art

* The **front cover embedded in the file** is cached on disk and shown in lists,
  the player, albums and playlists.
* Identical covers are stored once.
* A track with no embedded cover shows a neutral placeholder.
* You can set your own artwork for a playlist or an album.

## Playing music

* Play, pause, stop and seek.
* Volume from 0 to 100 with a mute toggle.
* Play a song, a whole list, a playlist, an album or a source.
* A **queue** that you can open, inspect and use as the play order.
* **Shuffle** and **repeat** (off, one, all), both queue-aware.
* **Gapless playback** — the next track is prepared before the current one ends.
* **Crossfade** — Off, or 1 to 12 seconds. It applies at the next track boundary
  and never cuts the track that is playing.
* A clear, one-sentence error when a file cannot be opened, instead of silence.

### Equalizer

* **20 bands**, in the AIMP band layout.
* **AIMP presets**, imported as stored.
* A **preamp** in dB, applied ahead of the bands.
* Changes apply to the audio already playing: no reload, no restart, no queue
  change.
* The equalizer is available on Windows because the Windows audio path supports
  it.

### Fullscreen player

* Large artwork with a blurred-artwork or artwork-colour backdrop.
* Title, artist, album and genre, with the transport next to the artwork.
* The live queue on the right.
* **F11** opens it; **Esc** closes it.

## Finding music

* Search across **Title, Artist, Album and Genre** in one search field.
* Accent folding: `bjork` finds `Björk`.
* Sort by **Title, Artist, Album, Genre or Recently added**.
* Filter the Songs list by **genre**.
* A full page of results is flagged, so nothing is silently hidden.
* The library is paged rather than loaded all at once.

## Playlists

* Create, rename and delete playlists.
* Add a description.
* Set or remove playlist artwork.
* Add songs from the library to a playlist.
* Remove songs from a playlist.
* Play a playlist as the queue, or shuffle it.
* Playlist membership has an explicit order.

## Albums

* Create your **own albums** — collections you build, not tag-derived releases.
* Add songs from the library.
* Rename an album.
* Set or remove album artwork.
* Play an album, starting from any of its tracks.

## Interface

* Dark by default, with **nine accent palettes**: green (default), blue, purple,
  pink, red, orange, yellow, teal and cyan.
* Optional **follow system theme**.
* Wide layout with a navigation sidebar and a Home-only Now Playing panel; a
  compact layout with a bottom bar on a narrow window.
* Sidebar widths and collapsed state are remembered.
* List or grid view for sources and albums, remembered per section.
* A persistent playback bar on every page.
* Home has three rows: **All Playlists**, **All Albums** and **Run That Back**
  (recently played songs).

## Keyboard control

* Default shortcuts for playback, queue, navigation, library, the fullscreen
  player, audio modes and general actions.
* Every shortcut can be **changed** from Settings and **reset** one by one or all
  at once.
* A **conflict check** warns when two actions share a key.
* Shortcuts work only while SPlowy has focus. Nothing is registered
  system-wide.

See [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md).

## Optional online identification

Off by default. When you turn it on, SPlowy can match a track against
**MusicBrainz** and fetch a cover from the **Cover Art Archive**.

* Only **Title, Artist and Album** are sent. Never audio, file names, paths or
  play history.
* No account or API key is needed.
* A match only adds identifiers and an optional cover to the local record.
* Embedded tags and embedded artwork are never overwritten.
* An uncertain or ambiguous match is left unresolved rather than guessed.
* A network failure never changes local metadata, and the app keeps working
  offline.
* A single track can be identified by choosing it, without turning the setting
  on for the whole library.

## What SPlowy does not do

These are real limits of the current Windows build, not a future-feature list:

* **No Android, iOS, macOS or Linux version.** Windows PC only.
* **No background playback.** Closing the window ends playback.
* **No Windows media keys or system media controls.** The Windows audio path
  does not provide them.
* **No output-device picker.** SPlowy uses the Windows default output device.
* **No writing tags to files.** The setting is shown as unavailable; tags are
  read only.
* **No acoustic fingerprinting.** Matching is by text, not by audio.
* **No cloud library, account, sync or sharing.**
* **No duplicate finder, no file conversion, no CD ripping.**
* **No automatic updates.**
* **No plugin system or themes beyond the nine accents.**
* **No "Liked songs" screen.** Liked tracks are stored, but the current interface
  does not present them.

## Honest notes about verification

* The Windows build has been run on the development machine: scanning, playback,
  playlists, albums, the equalizer, crossfade, gapless playback and the
  fullscreen player have been exercised there.
* A public installer has **not** been published. The packaged build has been
  tested on one PC, not on a wide range of hardware.
* No screenshots of an installed public release exist, because there is no
  public release yet.

If a feature on this page does not behave as described, that is a bug. Report it
in [Issues](../../issues) with the version, your Windows version and the steps
that show the problem.
