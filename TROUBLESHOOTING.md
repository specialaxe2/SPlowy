# SPlowy — troubleshooting

**SPlowy is currently available exclusively for Windows PC.**

No public installer exists yet. If you are reading this before the first public
release, most install problems cannot apply to you, because there is nothing
official to install. **SPlowy is currently available only for Windows PC. The
first public download is being prepared.**

## First, check the basics

* Windows 10 version 2004 (build 19041) or later, or Windows 11, x64.
* The app was downloaded from
  <https://github.com/specialaxe2/SPlowy-Downloads/releases> and nowhere else.
* The download finished. A partial file does not install.
* The music is on a disk or share that is connected and readable.

## Installation

### The package will not open or install

* Confirm the Windows version: press **Win + R**, type `winver`, press Enter. The
  version must be 2004 (build 19041) or later.
* Confirm the PC is 64-bit: **Settings → System → About → System type** must say
  "64-bit operating system, x64-based processor".
* Download the file again. Browsers can truncate a large download.
* On a managed PC, an organisation policy can block app packages. Ask your
  administrator. Do not change security policy yourself to force an install.

### Windows shows an unknown publisher or a security warning

An official public build is signed with a code-signing certificate, so Windows can
check its publisher. If Windows reports an unknown publisher, the file is not an
official public build. Delete it and download from the releases page again.

Never disable your security software or add a certificate to a trust store to make
an unknown file install.

### The install finishes but there is no Start-menu entry

Search the Start menu for **SPlowy**. If it is absent, open **Settings → Apps →
Installed apps** and check whether SPlowy is listed. If it is listed, repair or
reinstall through the package. If it is not listed, the install did not complete.

## Adding music

### Nothing appears after I add a folder

* Check that the folder actually contains supported audio files:
  `mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus`, `wav`.
* Open **Library → Sources** and check the track count on the source row. Zero
  means no supported files were found.
* Select **Scan now** on the source.
* Check the path. A typo in a typed path produces an empty source, not an error.

### A source shows an error after a scan

The walk could not finish. Common causes: the drive was disconnected, a network
share went offline, or a folder permission was refused. Reconnect the drive or
share and scan again. Tracks found before the failure are kept, and nothing is
marked missing by an unfinished scan.

### Files on a network share are slow

SPlowy reads each file's tags and cover on the first scan, which is the slow part
on a network share. Later scans skip unchanged files. If it is still too slow,
add the local folders instead and keep the share for occasional listening.

## Missing or unplayable tracks

### A track is marked missing

The file was moved, renamed, deleted, or its drive is disconnected. Connect the
drive or restore the file, then press **F5** to rescan. A restored file is
relinked in place, so playlists and history keep working.

### "… has no readable audio file"

The file exists but the decoder could not open it. Causes:

* the file is corrupt or incomplete;
* the file is not really the format its extension says;
* the file is locked by another program;
* the drive or share went away between the scan and playback.

Try the file in another player. If it plays there, rescan and try again.

### A file plays but shows a filename instead of a title

The file has no title tag. SPlowy falls back to the filename. Tags are read only;
edit them in another program, then rescan.

### An `.aac` file has no tags

Expected. `.aac` files are scanned and can play, but their tags are not read.

## Sound

### No sound, but the track is "playing"

* Check the Windows volume mixer: right-click the speaker icon in the taskbar,
  open **Volume mixer**, and check SPlowy's slider.
* Check SPlowy's own volume in **Settings → Audio**.
* Check the output device: SPlowy uses the Windows default device, so if you
  switched to headphones or a monitor, change the default in Windows.
* Check that the file really has audio and plays in another player.

### Volume changes have no effect

Volume applies to SPlowy's playback session. If another app or a system setting
overrides it, or no track is loaded, the change may not be audible.

### Playback stops when I close the window

Expected. Background playback is not supported on Windows in this version.

### Gapless playback or crossfade does not do anything

* Both are off by default. Turn them on in **Settings → Audio**, or use
  **Ctrl + Shift + G** and **Ctrl + Shift + C**.
* Check the capabilities panel at the top of the audio section. Features the
  current audio path cannot support are listed there with the reason.
* A very short track, or a track whose file cannot be opened, can make a boundary
  behave differently.
* Crossfade applies at the next boundary; it never cuts the track playing now.

### The equalizer page says it is unavailable

The page reports what the audio path supports. On Windows the equalizer is
available. If it is reported unavailable, the audio engine could not start —
restart SPlowy. If it persists, report it in Issues with your Windows version.

## Library and search

### Search does not find a song

* Check the spelling of the title, artist, album or genre. Search matches those
  four fields only, not file names or paths.
* Accents are folded (`bjork` finds `Björk`), but search is not fuzzy: a typo does
  not match.
* Make sure the track was found by a scan. An untagged file has only a
  filename-derived title, so search for that.

### A genre filter is empty

The filter lists the genres present in the library. If no file has a genre tag,
there is nothing to list.

### Sorting looks wrong for some tracks

Tracks with no artist or album sort as empty values rather than being dropped.
They are not missing; they simply have no value to sort by.

### Artwork is missing for an album

Artwork comes from the file's embedded front cover. If the files have no embedded
cover, a placeholder is shown. You can set artwork yourself on an album or a
playlist. Online identification can fetch a cover only when it is on and the
track has no embedded cover.

## Keyboard shortcuts

### A shortcut does nothing

* SPlowy must have focus. Shortcuts are not registered system-wide.
* While you type in a text field, keys the field needs stay with the field:
  Space, Ctrl + A, the arrow combinations.
* Check **Settings → Keyboard shortcuts** for a conflict. A key used by two
  actions is reported at the top of that page.

### I changed a shortcut and want it back

Use the reset button on the action's row, or **Reset all**. Resetting restores
every default from [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md).

## Stability and performance

### The app is slow on first use

The first scan reads the tags and embedded cover of every file. That is the
expensive part. Later scans skip unchanged files. A very large library also
takes longer to sort and search the first time.

### A scan uses a lot of disk activity

Reading embedded tags means opening each file. This is expected on a first scan.
It settles down when the library is indexed.

### The app does not start

* Restart the PC. A file lock from a previous run can outlive the window.
* Check free disk space on the drive that holds `Documents`.
* Start SPlowy again. If it still fails, report it in Issues with your Windows
  version and anything Windows shows in **Event Viewer → Windows Logs →
  Application**.

### My library looks empty after an update

Check that `Documents\slowy.sqlite` still exists. SPlowy stores the library
outside the application, so an update should keep it. If the file exists and the
app still shows nothing, do not rescan a delete-shaped source; open an issue
first, because a rescan is safe but the cause matters.

### I want to start over

1. Close SPlowy.
2. Back up, then delete `Documents\slowy.sqlite` and `Documents\SPlowy\`.
3. Start SPlowy and add your music again.

Your music files are unaffected by this.

## Reporting a problem

Open an issue in [Issues](../../issues) and include:

* the SPlowy version from **Settings → About**;
* your Windows version (from `winver`);
* what you did, what you expected, what happened;
* the exact error text, copied if possible;
* whether the file is local, on a USB drive or on a network share.

Do not attach music files, personal documents or your library database. A
description is enough.

See [SUPPORT.md](SUPPORT.md) for support expectations.
