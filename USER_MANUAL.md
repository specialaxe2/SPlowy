# SPlowy user manual

**SPlowy is currently available exclusively for Windows PC.**

This manual describes the Windows application, version 0.1.0 (build 6). No
public installer has been published yet — the first public download is being
prepared on the [releases page](https://github.com/specialaxe2/SPlowy-Downloads/releases).

---

## Contents

1. [What SPlowy does](#1-what-splowy-does)
2. [Starting SPlowy](#2-starting-splowy)
3. [A tour of the window](#3-a-tour-of-the-window)
4. [Adding your music](#4-adding-your-music)
5. [Scanning and rescans](#5-scanning-and-rescans)
6. [Library: Sources, Albums, Songs](#6-library-sources-albums-songs)
7. [Playing music](#7-playing-music)
8. [The queue](#8-the-queue)
9. [Playlists](#9-playlists)
10. [Albums](#10-albums)
11. [Search, sort and filter](#11-search-sort-and-filter)
12. [Gapless playback and crossfade](#12-gapless-playback-and-crossfade)
13. [The equalizer](#13-the-equalizer)
14. [The fullscreen player](#14-the-fullscreen-player)
15. [Home](#15-home)
16. [Settings reference](#16-settings-reference)
17. [Keyboard shortcuts](#17-keyboard-shortcuts)
18. [Where your data lives](#18-where-your-data-lives)
19. [Online identification and privacy](#19-online-identification-and-privacy)
20. [Errors and what they mean](#20-errors-and-what-they-mean)
21. [Limits of this version](#21-limits-of-this-version)
22. [Updating and removing SPlowy](#22-updating-and-removing-splowy)
23. [Getting help](#23-getting-help)

---

## 1. What SPlowy does

SPlowy is a music player and library for the music files you already have on your
Windows PC. You point it at a folder or at individual files. It reads what is
inside them, builds a library, and plays the files where they are.

Three promises shape everything else:

1. **Your files are yours.** SPlowy does not copy, move, rename, rewrite or
   delete your music. The only file operations it performs are in its own
   library database and its own artwork cache.
2. **It works offline.** No account, no login, no cloud, no telemetry. The
   optional online identification is off until you turn it on.
3. **It tells the truth.** A feature the Windows build cannot do is shown as
   unavailable, with the reason, rather than as a button that fails.

SPlowy runs on Windows only. There is no mobile, web or macOS version.

## 2. Starting SPlowy

Open **SPlowy** from the Start menu. A window titled **SPlowy** opens.

On startup, SPlowy:

1. Opens its library database.
2. Restores your appearance, audio and shortcut settings before the first frame
   is drawn.
3. Restores the window layout — sidebar width, collapsed sidebars and list or
   grid view.
4. Runs an incremental scan of enabled sources, if **Scan sources on launch** is
   on. It is on by default.

The first launch has no library. Go to **Library → Sources** and add music
(section 4).

Closing the window closes the app and stops playback. SPlowy does not keep
running in the background and does not add a notification-area icon.

## 3. A tour of the window

The window has up to four parts.

**Navigation sidebar (left).** Five destinations:

| Destination | What it holds |
| --- | --- |
| **Home** | Playlists, albums and recently played songs |
| **Search** | One search field for the whole library |
| **Library** | Sources, your albums and every song, in three tabs |
| **Playlists** | All playlists, with create, rename and delete |
| **Settings** | Appearance, audio, library, keyboard and about |

The sidebar can be collapsed and resized. On a narrow window the sidebar is
replaced by a bottom navigation bar, so the centre of the window keeps a usable
width.

**Home Now Playing panel (right).** On Home only, a panel shows the current
track. It can be collapsed and resized, and it steps aside automatically when
the window is too narrow.

**The page (centre).** The selected destination.

**Playback bar (bottom).** Always present. It shows the current cover, title and
artist, and carries the transport controls. From it you can open the queue and
the fullscreen player.

## 4. Adding your music

Open **Library → Sources** and select **Add source**. You have three choices.

### Choose a music folder

The standard Windows folder picker opens. Pick a folder. SPlowy scans that folder
and every subfolder inside it.

Use this for an album folder, an artist folder, or your whole music drive.

### Choose music files

The Windows file picker opens in multi-select mode. Each chosen file becomes its
own source, referenced in place.

Use this when you want a few specific songs and not their folders.

### Enter a path

Type a path, for example:

```
C:\Music\Live Recordings
```

or

```
D:\Audio\one-track.flac
```

The path can point at a folder or at a single audio file. Use this when the
picker is slow on a network share, or when you have the path on your clipboard.

### What SPlowy does with the source

* It keeps the path or file as a **reference**. Nothing is imported into a
  managed folder.
* It reads only audio files with these extensions:
  `mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus`, `wav`.
* It stores the source in the library, so the music appears after a restart
  without adding it again.
* A network location that needs a separate sign-in must be connected and signed
  in through Windows before SPlowy can read it.

### Disabling and removing sources

Each source row has a menu:

* **Scan now** — run a scan immediately.
* **Disable** — keep the source and its tracks, but skip it in scans.
* **Enable** — include the source in scans again.
* **Remove** — forget the source and its index entries. **Your files are not
  deleted.** Even when a delete option is requested, SPlowy refuses to touch
  files it does not own.

## 5. Scanning and rescans

A scan walks a source and compares what it finds with the library.

| Situation | What happens |
| --- | --- |
| File is new | A track entry is created and its tags and cover are read |
| File is unchanged | Nothing is re-read |
| Size or modified time changed | The file is re-read, and its tags and cover are refreshed |
| File is gone | The entry is marked **missing**, not deleted |
| A missing file returns | It is **relinked** in place, keeping playlists and history |
| Scan is cancelled | Nothing is marked missing, because the walk did not finish |

The source row shows a progress bar and counts while a scan runs. Only one source
scans at a time. A scan never changes a file.

**First scan vs later scans.** The first scan reads every file, so it takes
longer. Later scans skip unchanged files and are much faster.

**Interrupted scans.** If the app closes during a scan, the library keeps what
was already committed. The next scan continues from there.

**Scan on launch.** With **Scan sources on launch** on, enabled sources are
scanned when the app starts. You can turn this off in Settings, or use **F5** to
scan on demand.

## 6. Library: Sources, Albums, Songs

### Sources tab

The list of everything SPlowy scans. Each row shows the source name, its path,
its track count and, when relevant, how many tracks are missing. The menu holds
scan, enable/disable and remove. **Add source** sits at the top right.

Sources can be shown as a list or as a grid. The choice is remembered.

### Albums tab

Your **own** album collections. These are not releases read from tags; an album
exists because you created it and added songs to it. See section 10.

### Songs tab

Every track in the library, with:

* cover, title and the "artist · album · genre" line;
* a search field;
* sort order: **Title, Artist, Album, Genre, Recently added**;
* a **genre filter**;
* a per-track menu for **Add to playlist** and **Add to album**;
* selection, so several songs can be added at once. **Ctrl + A** selects all.

A full page of results is shown as a full page rather than silently truncated;
search or scroll to see more.

## 7. Playing music

Start playback by choosing a song, or by using a play control on a playlist,
album or source.

The playback bar shows the current cover, title, artist, position and duration,
and offers:

* play and pause;
* previous and next;
* seek, by dragging the progress bar;
* volume, from the Settings audio section or the volume shortcuts;
* mute;
* the queue;
* the fullscreen player.

Behaviour worth knowing:

* **The list you started from becomes the queue.** Playing a song from a search
  result queues the visible results; playing a playlist queues the playlist.
* **Shuffle and repeat are part of the queue.** Changing them does not restart
  the current track.
* **A missing or unreadable file does not freeze the app.** SPlowy shows a short
  message naming the problem and stops, instead of playing silence.
* **Playback stops when the window closes.** Windows background playback is not
  supported in this version.
* **Volume applies to SPlowy's playback session**, not to the whole system.

When a track has no album, the album field is simply absent. SPlowy does not
invent "Unknown Album".

## 8. The queue

Open the queue with the playback bar or **Ctrl + Q**.

The queue is the ordered list of what will play. It shows the current item and
everything after it. It follows the list you started playback from, and it is
what shuffle and repeat act on.

* **Shuffle** builds a shuffled order with the current track first, so the
  playing song is not interrupted.
* **Repeat off** stops at the end of the queue.
* **Repeat one** replays the current track.
* **Repeat all** wraps from the last item to the first.

## 9. Playlists

Open **Playlists** in the sidebar.

### Create

Select **New playlist**, type a name and confirm.

### Manage

The playlist's menu offers **Rename**, **Change artwork**, **Edit description**,
**Remove artwork** and **Delete**.

* **Change artwork** uses a Windows file picker. The chosen image is copied into
  SPlowy's artwork cache. Your original image is not modified.
* **Delete** removes the playlist, not the songs. The music files and the songs
  in the library are untouched.

### Add and remove songs

* From the Songs list, use the per-track menu and choose **Add to playlist**.
* From inside a playlist, use **Add songs** to pick tracks from the library.
* Remove a song with its per-track menu inside the playlist. This removes it from
  the playlist only.

### Play a playlist

Open the playlist and use play, or **Shuffle**. The playlist becomes the queue.

## 10. Albums

An album in SPlowy is a collection you build. It is not read from tags, so it can
group a soundtrack, a live set, a best-of or anything else exactly as you want.

Open **Library → Albums**.

* **New album** creates an empty collection with a name.
* **Add songs** adds tracks from the library.
* The album menu offers **Rename**, **Change artwork** and **Remove artwork**.
* Play an album to queue its tracks in order.
* Remove a track from an album with its per-track menu; the song stays in the
  library.

Albums appear on Home and in the library, and can be shown as a list or a grid.

## 11. Search, sort and filter

**Search** has one field. It matches:

* **Title**
* **Artist**
* **Album**
* **Genre**

Matching ignores case and accents, so `bjork` finds `Björk` and `strasse` finds
`Straße`. A blank search returns the library.

Results update as you type. Each result shows the cover, the title and the
"artist · album · genre" line, and can be played or added to a playlist or album.
When a result set is long, the list is paged; SPlowy does not silently drop the
rest.

**Songs** adds sorting and filtering:

* Sort: **Title**, **Artist**, **Album**, **Genre**, **Recently added**.
* Filter by one genre, taken from the genres actually present in the library.
* Ties are broken by track identity, so the order is stable between visits.

## 12. Gapless playback and crossfade

Both live in **Settings → Audio**. Both are available on Windows because the
Windows audio path supports them.

### Gapless playback

Gapless means the next track starts without a silent gap. SPlowy prepares the
next file while the current one is still playing. Turn it on or off with the
switch, or **Ctrl + Shift + G**.

### Crossfade

Crossfade overlaps the end of one track with the start of the next. Choose:

* **Off**
* **1 s** to **12 s**, in whole seconds

The change applies from the next track boundary. The track that is playing is
never cut or restarted. **Ctrl + Shift + C** toggles crossfade.

Crossfade needs a second audio player for the overlap. If the audio engine cannot
provide it, Settings says so instead of offering a length that would not work.

## 13. The equalizer

Open **Settings → Audio → Equalizer**, or press **Ctrl + E** (or **Ctrl + Shift +
E** to toggle it on and off).

The equalizer has:

* an **on/off switch**;
* **20 bands**, in the AIMP band layout;
* **AIMP presets**, loaded with their stored values;
* a **preamp** in dB, applied ahead of the bands so a boost has room before it
  clips.

Changes apply to the audio that is already playing. Nothing reloads, the queue
does not move, and the position is kept. Manual changes to the bands make the
preset read **Custom**.

On a platform whose audio path cannot filter the signal, the page says so instead
of showing sliders that do nothing. On Windows the equalizer is available.

## 14. The fullscreen player

Press **F11**, or use the expand control on the playback bar.

The fullscreen player fills the screen with:

* large artwork;
* title, artist, album and genre;
* the transport;
* the live queue beside the artwork;
* a backdrop of either **Blurred artwork** or **Artwork colour**.

**Esc** returns to the normal window. The fullscreen player is a view of the same
playback session, not a second player: the queue and the sound are the same ones
the playback bar controls.

## 15. Home

Home is a starting point, not a second library. It has three rows, each with up
to five items:

* **All Playlists**
* **All Albums**
* **Run That Back** — songs you played recently

Select a card to open the playlist or album, or to play a song with its row as
the queue. The Now Playing panel on the right shows the current track.

## 16. Settings reference

### Appearance

| Setting | Default | What it does |
| --- | --- | --- |
| **Palette** | Green | Nine accents, each built for light and dark: green, blue, purple, pink, red, orange, yellow, teal, cyan |
| **Follow system theme** | Off | Uses the Windows light or dark preference. Off means SPlowy stays dark. |

### Audio

| Setting | Default | What it does |
| --- | --- | --- |
| **Gapless playback** | Off | Starts the next track without a gap |
| **Crossfade** | Off | Overlaps track boundaries; Off to 12 s |
| **Equalizer** | Off | Opens the 20-band equalizer |
| **Volume** | 100% | Playback volume for this session |

A capabilities panel at the top of the section lists what the current audio path
supports, and why anything unavailable is unavailable.

### Library

| Setting | Default | What it does |
| --- | --- | --- |
| **Scan sources on launch** | On | Scans enabled sources when the app starts |
| **Identify tracks online** | Off | Allows MusicBrainz matching and Cover Art Archive covers |
| **Identify unmatched tracks** | — | Runs one identification pass over eligible tracks; needs the setting above |
| **Write tags to files** | Off | Shown as **unavailable**. SPlowy reads tags and does not write them. |

### Keyboard

| Setting | What it does |
| --- | --- |
| **Keyboard shortcuts** | Opens the full list; every key can be changed |

### About

Shows the application version, a short statement that SPlowy is local-library
first, and a short statement that nothing leaves the device unless online
identification is turned on.

All settings are stored in the library database, not in the Windows registry.
They survive an update, a reinstall and an uninstall, along with the library.

## 17. Keyboard shortcuts

Every default shortcut, and how to change one:

See [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md).

The short version:

* **Space** play or pause.
* **Ctrl + Right / Ctrl + Left** next or previous.
* **Ctrl + Q** queue.
* **Ctrl + 1…5** Home, Search, Library, Playlists, Settings.
* **Ctrl + F** focus search.
* **Ctrl + /** the shortcut list.
* **F11** fullscreen; **Esc** to leave it.

Shortcuts work while SPlowy has focus. They are not registered system-wide, so
they never take a key from another app. While you type in a search field, keys
that a text field needs — Space, Ctrl + A, the arrow combinations — stay with the
text field.

## 18. Where your data lives

| Data | Location |
| --- | --- |
| Library database: tracks, playlists, albums, settings, history | `Documents\slowy.sqlite` |
| Artwork cache: embedded covers, external covers, artwork you set | `Documents\SPlowy\artwork\` |
| Migration receipt | `Documents\SPlowy\data-migration.json` |

The database is a normal SQLite file. It is safe to copy while SPlowy is closed.
That copy is a complete backup of your library, playlists and settings — not of
your music, which is still where you keep it.

Uninstalling SPlowy does not remove these folders or your music.

## 19. Online identification and privacy

Off by default. Turn it on in **Settings → Library → Identify tracks online**.

When it is on, SPlowy can match a track against **MusicBrainz** by text and fetch
a cover from the **Cover Art Archive**.

What is sent:

* **Title**
* **Artist**
* **Album**, when present

What is never sent:

* audio or any part of the file;
* the file name or path;
* file size, codec or bitrate;
* your play history or play counts.

There is no field in the request that could carry them.

A match can add:

* MusicBrainz identifiers to the local record;
* an optional cover image, cached on disk.

A match **cannot**:

* change your embedded Title, Artist, Album or Genre;
* replace a cover that is embedded in the file;
* claim a match it is not confident about — an ambiguous or weak result is left
  unresolved.

Requests are sent at MusicBrainz's documented rate and identify SPlowy as the
client. No account, key or personal detail is used. With the network off,
everything except identification still works.

See [PRIVACY.md](PRIVACY.md) for the full statement.

## 20. Errors and what they mean

SPlowy reports problems as one short sentence. The common ones:

| Message | Meaning | What to do |
| --- | --- | --- |
| "… has no readable audio file." | The file is missing, moved, locked, or not a format the decoder opens | Check the file, then rescan with **F5** |
| "No readable audio files here." | Every file in the chosen list is unreadable | Check the folder and file types |
| "Could not start playback: …" | The audio engine refused the request | Try another track; restart SPlowy |
| "Scan failed: …" | The source could not be read to the end | Check that the drive or share is connected, then scan again |
| "That track has no readable audio file." | A chosen track's file is unavailable | Rescan the source |
| "Could not add: …" | A playlist or album write failed | Try again; check free disk space |

When a scan cannot finish, the tracks already found are kept and nothing is
marked missing. A failure never deletes library data.

## 21. Limits of this version

* **Windows PC only.** No Android, iOS, macOS, Linux or web version exists.
* **No background playback or media keys.** Closing the window stops playback.
* **No output-device picker.** The Windows default output device is used.
* **No writing tags.** Tags are read only.
* **No acoustic fingerprinting.** Matching uses text.
* **No "Liked songs" screen.** Liked tracks are stored but not shown.
* **No duplicate finder, conversion or CD ripping.**
* **No automatic updates.**
* **No cloud sync, account, sharing or store.**
* **No public installer yet.** The first public download is being prepared.

## 22. Updating and removing SPlowy

**Updating.** There is no automatic updater. When a newer version is published on
the [releases page](https://github.com/specialaxe2/SPlowy-Downloads/releases),
installing it replaces the old version in place. Your library is kept.

**Removing.** Use **Settings → Apps → Installed apps → SPlowy → Uninstall**. The
app is removed; the database, the artwork cache and every music file stay.

To remove the library data as well, close SPlowy and delete
`Documents\slowy.sqlite` and `Documents\SPlowy` by hand.

There is no promised update schedule. Release notes describe what changed; they
do not promise when the next version arrives.

## 23. Getting help

* Read [TROUBLESHOOTING.md](TROUBLESHOOTING.md) first.
* Check [FAQ.md](FAQ.md).
* Open an issue in [Issues](../../issues) with:
  * the SPlowy version from **Settings → About**;
  * your Windows version;
  * what you did, what you expected and what happened;
  * a screenshot, if the problem is visual.

Please do not attach music files or personal documents. A description of the
file type and where it is stored is enough.

Support is best effort by one developer. There is no paid support, no response
guarantee and no service-level agreement. See [SUPPORT.md](SUPPORT.md).
