# SPlowy user manual

SPlowy is available for **Windows PC** (0.3.0, build 8) and **Android** (0.3.0,
build 8). This manual describes the Windows application in detail, then gives an
[Android guide](#25-android-guide) with the differences and Android-only steps.

New here? Start with [FIRST_STEPS.md](FIRST_STEPS.md) for a five-minute tour,
then come back for the detail. If you want to know what a feature is *for* rather
than where it lives, read [FEATURES.md](FEATURES.md).

---

## Contents

1. [What SPlowy does](#1-what-splowy-does)
2. [Your first five minutes](#2-your-first-five-minutes)
3. [Starting SPlowy](#3-starting-splowy)
4. [A tour of the window](#4-a-tour-of-the-window)
5. [Adding your music](#5-adding-your-music)
6. [Scanning and rescans](#6-scanning-and-rescans)
7. [Library: Sources, Albums, Songs](#7-library-sources-albums-songs)
8. [Playing music](#8-playing-music)
9. [The queue](#9-the-queue)
10. [Playlists](#10-playlists)
11. [Albums](#11-albums)
12. [Search, sort and filter](#12-search-sort-and-filter)
13. [Gapless playback and crossfade](#13-gapless-playback-and-crossfade)
14. [The equalizer](#14-the-equalizer)
15. [The fullscreen player](#15-the-fullscreen-player)
16. [Home](#16-home)
17. [Settings reference](#17-settings-reference)
18. [Keyboard shortcuts](#18-keyboard-shortcuts)
19. [Where your data lives](#19-where-your-data-lives)
20. [Online identification and privacy](#20-online-identification-and-privacy)
21. [Errors and what they mean](#21-errors-and-what-they-mean)
22. [Limits of this version](#22-limits-of-this-version)
23. [Updating and removing SPlowy](#23-updating-and-removing-splowy)
24. [Getting help](#24-getting-help)
25. [Android guide](#25-android-guide)

---

## 1. What SPlowy does

SPlowy is a music player and library for the music files you already have on your
Windows PC. You point it at a folder or at individual files. It reads what is
inside them, builds a library, and plays the files where they are.

Three promises shape everything else:

1. **Your files are yours.** SPlowy does not copy, move, rename or delete your
   music. It writes its own library database and artwork cache. On Windows, the
   one change it makes to a music file is when you choose **Edit metadata** in a
   playlist and save.
2. **It works offline.** No account, no login, no cloud, no telemetry. The
   optional online identification is off until you turn it on.
3. **It tells the truth.** A feature the Windows build cannot do is shown as
   unavailable, with the reason, rather than as a button that fails.

SPlowy is free to use, and it is intended to stay free. It has no account, no
subscription and no adverts. Contributions are voluntary and unlock nothing.

SPlowy runs on Windows PC and Android. There is no iPhone, iPad, macOS, Linux
or web version. Where this manual says "Windows", the behaviour described is
Windows-specific; see the [Android guide](#25-android-guide) for Android.

## 2. Your first five minutes

1. Open **SPlowy** from the Start menu.
2. Select **Library** in the sidebar, then the **Sources** tab.
3. Select **Add source** → **Choose music folder** and pick the folder that holds
   your music.
4. Wait while the source row shows progress. It ends with a track count.
5. Open **Library → Songs**, or **Home**, and select a song to play it.
6. Use **Space** to pause, **Ctrl + Q** to see the queue, and **F11** for the
   fullscreen player.

That is the whole app in six steps. Everything below is detail.

## 3. Starting SPlowy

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
(section 5).

Closing the window closes the app and stops playback. SPlowy does not keep
running in the background and does not add a notification-area icon.

## 4. A tour of the window

<img src="media/screenshots/home.png" alt="The SPlowy window: navigation sidebar on the left, Home with its three rows in the centre, the Now Playing panel on the right and the playback bar along the bottom" width="900">

*The window on first run: sidebar, page, Now Playing panel and the playback bar.*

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
track. It can be collapsed and resized, and it steps aside automatically when the
window is too narrow.

**The page (centre).** The selected destination.

**Playback bar (bottom).** Always present while something is queued. It shows the
current cover, title and artist, and carries the transport controls. From it you
can open the queue and the fullscreen player.

**Tip.** **Ctrl + 1** to **Ctrl + 5** move between Home, Search, Library,
Playlists and Settings without using the sidebar.

## 5. Adding your music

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
* **Pin to library** / **Unpin from library** — keep a source at the top, or
  release it.
* **Remove** — forget the source and its index entries. **Your files are not
  deleted.** SPlowy refuses to touch files it does not own.

## 6. Scanning and rescans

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

## 7. Library: Sources, Albums, Songs

<img src="media/screenshots/library.png" alt="The SPlowy Library on the Sources tab, listing music folders and single tracks with their track counts and scan times, and an Add source button at the top right" width="900">

*Library → Sources: the list view, with the list/grid switch and Add source at the
top right.*

### Sources tab

The list of everything SPlowy scans. Each row shows the source name, its type,
its track count and, when relevant, how many tracks are missing. The menu holds
scan, pin, enable/disable and remove. **Add source** sits at the top right.

Sources can be shown as a list or as a grid. The choice is remembered.

### Albums tab

Your **own** album collections. These are not releases read from tags; an album
exists because you created it and added songs to it. See section 11.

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

## 8. Playing music

Start playback by choosing a song, or by using a play control on a playlist,
album or source.

The playback bar shows the current cover, title, artist, position and duration,
and offers:

* play and pause;
* previous and next;
* seek, by dragging the progress bar;
* volume, from the Settings audio section or the volume shortcuts;
* mute;
* shuffle and repeat;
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
* **Restart the current track** with **Ctrl + R** if you want it from the top.

When a track has no album, the album field is simply absent. SPlowy does not
invent "Unknown Album".

**Tip.** Mute is **Ctrl + M**. Volume is **Ctrl + Up** and **Ctrl + Down**, in
steps, without opening Settings.

## 9. The queue

Open the queue with the queue control on the playback bar, or **Ctrl + Q**.

The queue is the ordered list of what will play. It shows the current item and
everything after it. It follows the list you started playback from, and it is
what shuffle and repeat act on.

* **Shuffle** builds a shuffled order with the current track first, so the
  playing song is not interrupted.
* **Repeat off** stops at the end of the queue.
* **Repeat one** replays the current track.
* **Repeat all** wraps from the last item to the first.

From the queue dialog you can:

* select a row to jump to that song;
* remove a row with its remove button — the song stays in your library;
* press **Esc** to close.

**Tip.** To **reorder** the queue, open the fullscreen player (**F11**) and drag
a row by the handle on its right. The queue dialog is for looking and removing;
the fullscreen player is for arranging.

## 10. Playlists

Open **Playlists** in the sidebar.

### Create

Select **New playlist**, type a name and confirm.

### Manage

The playlist's menu offers **Rename**, **Change artwork**, **Edit description**,
**Remove artwork**, **Pin to library** and **Delete**.

* **Change artwork** uses a Windows file picker. The chosen image is copied into
  SPlowy's artwork cache. Your original image is not modified.
* **Edit description** adds a short note to the playlist, shown on its page.
* **Delete** removes the playlist, not the songs. The music files and the songs
  in the library are untouched.

### Add and remove songs

* From the Songs list, use the per-track menu and choose **Add to playlist**.
* From inside a playlist, use **Add songs** to pick tracks from the library.
* On Windows, each playlist row has a three-dot menu with **Edit metadata** and
  **Remove from playlist**.
* **Remove from playlist** removes the song from the playlist only. The audio
  file is not deleted.

### Edit song metadata (Windows)

1. Open a playlist and open the three-dot menu on a song row.
2. Choose **Edit metadata**.
3. Change **Title**, **Artist** or **Genre**, or choose **Choose image…** to
   replace the cover art with a JPG or PNG file (up to 8 MB).
4. Choose **Save changes**. SPlowy writes the values into the audio file itself,
   not only into its library database, and shows a saving state while it does.

Title is required. Leaving Artist or Genre empty removes it from the file.
Other tags, such as album or comment, are kept. The audio is not re-encoded, so
it sounds exactly as before. Changes appear at once in the library, search,
genres, artists, albums, artwork and the queue.

Supported files: MP3 (ID3v2.3 and ID3v2.4), FLAC, M4A/M4B and WAV. OGG, OGA,
Opus, AAC and MP3 files with old ID3v2.2 tags show a clear message and cannot be
edited. If you close the editor with unsaved changes, SPlowy asks before
discarding them. Android does not have this editor.

### Reorder tracks

Drag a row up or down inside the playlist. The new order is saved as the
playlist's order.

### Play a playlist

Open the playlist and use play, or **Shuffle**. The playlist becomes the queue.

### Manual Mix (Windows)

A user playlist with N songs has N−1 boundaries between neighbouring songs.
**Mix** opens the playlist-wide Manual Mix workspace; **albums are not
eligible**.

* **Playlist overview.** Every adjacent pair has its own duration bar. Adjust a
  bar directly, or select it to open the detailed two-track editor. All changes
  share one draft until you choose **Save**; **Cancel** and leaving with unsaved
  changes ask before discarding.
* **Detailed editor.** Track A (outgoing) and Track B (incoming) each show
  artwork, title, artist, metadata, their own waveform lane and fade envelope.
  The central region shows both lanes, the overlap window, the preview position
  and visually distinct envelope curves. A prominent duration slider (1–30
  seconds) stays synchronous with the overview bar.
* **Fade controls.** Choose the outgoing Track A **Fade Out** curve and the
  incoming Track B **Fade In** curve separately: **Linear**, **Equal Power** or
  **Pure Track**. These are saved per transition. Manual Mix does not read or
  change the global **Crossfade** setting in Settings → Audio.
* **Positions and viewport.** Drag a track's waveform or timeline to save its
  outgoing/incoming position, and choose a 4, 8 or 16-bar viewport. When actual
  BPM is unavailable, bar navigation uses the documented reference behaviour.
* **Formats and waveform fallback.** Duration, envelope, position and Save
  controls work for every supported playback format, including MP3, FLAC, WAV,
  M4A/AAC and OGG. Real peak extraction is cached and runs outside the audio
  callback. If peaks are unavailable, a clearly labelled neutral lane is shown
  and the track timeline is used; no samples are invented. OGG Vorbis currently
  uses this labelled fallback.
* **Preview and normal playback.** **Preview** plays the selected pair through
  the existing two-deck Manual Mix engine, suspends the normal queue and restores
  it paused. After **Save**, normal playlist playback of that playlist preloads
  the next track and executes each saved transition at the correct boundary,
  using the same transition-plan and envelope calculations as Preview.
* **Persistence.** Saved transitions are tied to stable playlist-entry
  identities, keep playlist order, handle duplicate tracks, reorder and removal,
  and survive a restart. Database schema v10 repairs older v9 databases that
  were missing the waveform-position columns without deleting saved transitions.

Manual Mix is **Windows only**; Android does not show it.

## 11. Albums

An album in SPlowy is a collection you build. It is not read from tags, so it can
group a soundtrack, a live set, a best-of or anything else exactly as you want.

Open **Library → Albums**.

* **New album** creates an empty collection with a name.
* **Add songs** adds tracks from the library.
* The album menu offers **Rename**, **Change artwork**, **Remove artwork**,
  **Pin to library** and **Delete**.
* Play an album to queue its tracks in order.
* Remove a track from an album with its per-track menu; the song stays in the
  library.

Albums appear on Home and in the library, and can be shown as a list or a grid.

**Tip.** Use albums for *grouping* music that belongs together, and playlists for
*ordering* music for a session. Both keep only references, never copies.

## 12. Search, sort and filter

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

**Tip.** **Ctrl + F** puts the cursor in the search field from anywhere.

## 13. Gapless playback and crossfade

Both live in **Settings → Audio**. Both are available on Windows because the
Windows audio path supports them. Playlist Manual Mix transitions (Windows) are
a separate system: they use their own saved duration and fade-out/fade-in
envelopes and do not read this global Crossfade setting.

### Gapless playback

Gapless means the next track starts without a silent gap. SPlowy prepares the
next file while the current one is still playing. Turn it on or off with the
switch, or **Ctrl + Shift + G**.

Nothing is overlapped and nothing is added: the music simply continues from one
file into the next. Use it for live albums, DJ sets and classical works.

### Crossfade

Crossfade overlaps the end of one track with the start of the next. Choose:

* **Off**
* **1 s** to **12 s**, in whole seconds

The change applies from the next track boundary. The track that is playing is
never cut or restarted. **Ctrl + Shift + C** toggles crossfade.

Crossfade needs a second audio player for the overlap. If the audio engine cannot
provide it, Settings says so instead of offering a length that would not work.

### Which one wins?

If crossfade is set to a length above Off, it owns the track boundary. Turn
crossfade off and gapless takes the boundary back. Gapless even says so in its own
subtitle, so you are not left guessing why an album suddenly blends.

| | Crossfade | Gapless |
| --- | --- | --- |
| Tracks overlap | Yes | No |
| Silence is added | No | No |
| Best for | Playlists, mixes | Live albums, continuous works |

## 14. The equalizer

Open **Settings → Audio → Equalizer**, or press **Ctrl + E** (or **Ctrl + Shift +
E** to toggle it on and off).

The equalizer has:

* an **on/off switch**;
* **20 bands**, in the AIMP band layout, from 31.5 Hz to 22 kHz;
* **25 AIMP presets**, loaded with their stored values;
* a **preamp** in dB, applied ahead of the bands so a boost has room before it
  clips.

Adjusting a band:

1. Turn the equalizer on. The sliders stay read-only while it is off.
2. Choose a preset if you want a starting curve, or start from flat.
3. Drag a band slider. Each band moves between −15 dB and +15 dB.
4. Watch the value above the slider; it shows the gain in dB.
5. Use the preamp slider if a strong boost starts to distort, or if everything is
   simply too loud.

Changes apply to the audio that is already playing. Nothing reloads, the queue
does not move, and the position is kept. Manual changes to the bands make the
preset read **Custom**.

On a platform whose audio path cannot filter the signal, the page says so instead
of showing sliders that do nothing. On Windows the equalizer is available.

**Tip.** There is no named "save my preset" control: your curve is stored as the
current curve. Write down the band values if you want to rebuild a curve later.

## 15. The fullscreen player

Press **F11**, or use the expand control on the playback bar.

<img src="media/screenshots/fullscreen-player.png" alt="The SPlowy fullscreen player: large artwork, title, artist, transport controls and progress on the left, the live queue with drag handles on the right" width="900">

*The fullscreen player, with the queue beside the artwork.*

The fullscreen player fills the screen with:

* large artwork;
* the track title and artist;
* the transport, with repeat and shuffle;
* the progress bar and its two times;
* the live queue beside the artwork, with a drag handle on each row;
* a backdrop of either **Blurred artwork** or **Artwork colour**.

**Esc** returns to the normal window. The exit button in the queue header does
the same. The fullscreen player is a view of the same playback session, not a
second player: the queue and the sound are the same ones the playback bar
controls.

**Tip.** On a narrow window the two halves stack and the page scrolls, so the
queue is never squeezed out.

## 16. Home

Home is a starting point, not a second library. It has three rows, each with up
to five items:

* **All Playlists**
* **All Albums**
* **Run That Back** — songs you played recently

Select a card to open the playlist or album, or to play a song with its row as
the queue. The Now Playing panel on the right shows the current track.

When a row is empty, it says why: no playlists yet, no albums yet, or add a
source and scan it to fill the songs row.

## 17. Settings reference

### Appearance

| Setting | Default | What it does |
| --- | --- | --- |
| **Palette** | Green | Nine accents, each built for light and dark: green, blue, purple, pink, red, orange, yellow, teal, cyan |
| **Follow system theme** | Off | Uses the system light or dark preference. Off means SPlowy stays dark. |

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
| **Write tags to files** | Off | Shown as **unavailable**. On Windows, manual editing uses **Edit metadata** in a playlist row. |

### Keyboard

| Setting | What it does |
| --- | --- |
| **Keyboard shortcuts** | Opens the full list; every key can be changed. Designed for a physical keyboard (Windows); on Android the app is driven by touch and the system media buttons. |

### About

Shows the application version, a short statement that SPlowy is local-library
first, and a short statement that nothing leaves the device unless online
identification is turned on.

All settings are stored in the library database, not in the Windows registry. On
Windows they survive an update and a reinstall, along with the library. On
Android they stay across updates installed over the existing app and are removed
when you uninstall the app.

## 18. Keyboard shortcuts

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

## 19. Where your data lives

| Data | Location |
| --- | --- |
| Library database: tracks, playlists, albums, settings, history | `Documents\slowy.sqlite` |
| Artwork cache: embedded covers, external covers, artwork you set | `Documents\SPlowy\artwork\` |
| Migration receipt | `Documents\SPlowy\data-migration.json` |

The database is a normal SQLite file. It is safe to copy while SPlowy is closed.
That copy is a complete backup of your library, playlists and settings — not of
your music, which is still where you keep it.

Uninstalling SPlowy does not remove these folders or your music.

## 20. Online identification and privacy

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

## 21. Errors and what they mean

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

More help is in [TROUBLESHOOTING.md](TROUBLESHOOTING.md).

## 22. Limits of this version

These limits apply to the **Windows** version (0.3.0, build 8). The
[Android guide](#25-android-guide) lists Android differences.

* **No iPhone, iPad, macOS, Linux or web version.** Available for Windows PC
  and Android only.
* **No background playback or media keys.** On Windows, closing the window stops
  playback. (Android has both.)
* **No output-device picker.** The Windows default output device is used.
* **Tag editing has limits.** Manual metadata editing works for MP3, FLAC,
  M4A/M4B and WAV only. OGG, OGA, Opus, AAC and old ID3v2.2 MP3 files are
  rejected with a message. Android cannot edit tags.
* **No acoustic fingerprinting.** Matching uses text.
* **No named user equalizer presets.** A curve is stored as the current curve.
* **No "Liked songs" screen.** Liked tracks are stored but not shown.
* **No duplicate finder, conversion or CD ripping.**
* **No automatic updates.**
* **No cloud sync, account, sharing or store.**
* **No keyboard shortcuts on Android.**
* **Manual Mix is Windows only.** Android playlists have no Manual Mix editor or
  saved per-pair transitions.
* **Waveform fallback.** Precise WAV peaks are preferred; OGG Vorbis and files
  without readable peaks use a clearly labelled neutral fallback, never invented
  samples. BPM/bar navigation uses the documented reference when actual BPM is
  unavailable.

## 23. Updating and removing SPlowy

**Updating.** There is no automatic updater. When a newer version is published on
the [releases page](https://github.com/specialaxe2/SPlowy/releases),
installing it replaces the old version in place. Your library is kept.

**Removing.** Use **Settings → Apps → Installed apps → SPlowy → Uninstall**. The
app is removed; the database, the artwork cache and every music file stay.

To remove the library data as well, close SPlowy and delete
`Documents\slowy.sqlite` and `Documents\SPlowy` by hand.

There is no promised update schedule. Release notes describe what changed; they
do not promise when the next version arrives.

## 24. Getting help

* Read [TROUBLESHOOTING.md](TROUBLESHOOTING.md) first.
* Check [FAQ.md](FAQ.md).
* Open an issue in [Issues](../../issues) with:
  * the SPlowy version from **Settings → About**;
  * your platform: your Windows version, or your Android version and device
    model;
  * what you did, what you expected and what happened;
  * a screenshot, if the problem is visual.

Please do not attach music files or personal documents. A description of the
file type and where it is stored is enough.

Support is best effort by one developer. There is no paid support, no response
guarantee and no service-level agreement. See [SUPPORT.md](SUPPORT.md).

## 25. Android guide

This section covers what is different on Android. Everything the earlier
sections say about the library, playlists, albums, search, sorting, queue,
crossfade, gapless playback and the 20-band equalizer applies to Android too;
Android is driven by touch and the system media buttons, and has no typed path
source.

### Installing and first launch on Android

SPlowy for Android comes as an APK from the
[v0.3.0 release](https://github.com/specialaxe2/SPlowy/releases/tag/v0.3.0).
Full steps, including the Android security warning, are in
[INSTALLATION.md](INSTALLATION.md#android-installation).

On first launch the app has no library. Open **Library → Sources** and add your
music.

### Android: adding your music

1. Open **Library → Sources** and tap **Add source**.
2. Choose **Choose a music folder** to add a folder and its subfolders, or
   **Choose music files** to add individual songs.
3. In the Android picker, pick the folder or files and tap **Use this folder** /
   **Allow** when Android asks.
4. Wait for the scan. The source row shows a track count and the scan time.

Android keeps this permission across restarts and reboots. SPlowy does not ask
for broad storage permission and does not scan your whole storage. If the folder
is moved, deleted or its permission is removed, the affected tracks are marked
missing and stay in your playlists until the folder is added again.

### Android playback and background audio

* Tap a song to play it. The list you tapped from becomes the queue.
* The playback bar at the bottom offers play/pause, previous, next, seek and
  queue controls. Tap the bar to open the full player.
* **Settings → Audio** holds gapless playback, crossfade (off, or 1–12 seconds),
  the 20-band equalizer and volume.
* **Background playback:** press Home or lock the screen and playback continues.
  A media notification shows the cover, title and artist with previous,
  play/pause and next buttons. The lock screen and the Android media panel show
  the same controls.
* **Headphones and Bluetooth:** unplugging headphones pauses playback. Headphone
  and Bluetooth media buttons work while the app is running and the media
  session is active.
* **Audio focus:** playback pauses for calls and other apps that take over sound,
  and resumes when the interruption ends unless the other app keeps the focus. A
  short notification sound ducks the volume briefly instead of pausing.
* **Notification permission (Android 13 and later):** SPlowy asks once, the first
  time playback starts. If you deny it, playback still works without a media
  notification. You can allow it later in **Settings → Apps → SPlowy →
  Notifications**.

### Android: where your data lives

| Data | Location |
| --- | --- |
| Library database: tracks, playlists, albums, settings, history | App private storage |
| Artwork cache | App private storage |

Your music files are never copied into the app. Android removes the library
database, playlists, settings and artwork cache when you uninstall SPlowy. Your
music files stay where they are.

### Android: updating and removing SPlowy

**Updating.** Install the newer APK over the old one. If Android reports a
signature conflict, uninstall the old version first (this clears the app's
library database and settings, not your music), then install the new APK and add
your music again.

**Removing.** Long-press **SPlowy** in the app list, or open **Settings → Apps →
SPlowy**, and choose **Uninstall**. Your music files are not removed.

### Android: limits and unverified hardware behaviour

* No typed path source; keyboard shortcuts are designed for a physical
  keyboard on Windows (Android is driven by touch and system media buttons).
* No MediaStore scanning; music is added through the Android file picker.
* No tag writing and no acoustic fingerprinting, same as Windows.
* The APK is self-signed, not distributed through Google Play, and has no
automatic update.
* Before the 0.2.0 release, Android features were exercised on an Android 12
  emulator (API 32). Physical Bluetooth headsets, hardware media buttons, real
  lock-screen rendering, screen-off playback and the Android 13+ notification
  permission prompt were not tested on a physical phone before release. If one
  of these behaves differently on your device, please report it in
  [Issues](../../issues).
