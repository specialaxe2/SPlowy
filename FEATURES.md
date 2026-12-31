# SPlowy features, explained

SPlowy is available for **Windows PC** (0.3.0, build 8) and **Android** (0.3.0,
build 8). Most features work the same on both. This guide names the platform
whenever something differs, and section **G** lists what each platform does
not do.

This guide explains every feature of SPlowy the same way, so you can read only
the parts you need:

* **What it is** — the idea in one or two sentences.
* **What it does in SPlowy** — the actual behaviour, as implemented.
* **Why you would use it** — the practical benefit.
* **How to use it** — where the control is and what to click.
* **Tips** — only where something is genuinely non-obvious.

Prefer a walkthrough of the screens? Read [USER_MANUAL.md](USER_MANUAL.md). Want
the key list only? See [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md).

---

## Contents

* **A.** Playback: play and pause, crossfade, playlist Manual Mix (Windows),
  gapless, equalizer, queue, shuffle and repeat, the playback bar, the fullscreen
  player, Android background playback
* **B.** Music library: sources, songs, albums, search, missing files,
  optional online identification
* **C.** Playlists
* **D.** Appearance and personalization
* **E.** Keyboard shortcuts
* **F.** Settings
* **G.** What SPlowy does not do
* **H.** How these descriptions were checked

---

## A. Playback 🎵

### Play and Pause

**What it is.** The basic control: start the track that is selected, stop it, and
carry on from the same place.

**What it does in SPlowy.** Pressing play on a song starts that song and makes
the list you pressed it from the queue. The playback bar at the bottom of the
window then shows the cover, title, artist, position and total length. Pause
holds the position; play continues from it. **Ctrl + R** restarts the current
track from the beginning.

**Why you would use it.** It is the control you use most. Because the list you
started from becomes the queue, playing one song from a playlist keeps playing
that playlist, and playing a search result keeps playing the search results.

**How to use it.**

1. Open **Library → Songs**, a playlist, an album or a source.
2. Select a song, or select the play control at the top of a playlist or album.
3. Use **Space** or the round button in the playback bar to pause and resume.

If a file cannot be read, SPlowy shows a short message that names the problem
instead of playing silence.

**Tip.** The progress bar in the playback bar can be dragged to any point in the
track, and the two small numbers beside it show elapsed and total time.

### Crossfade

**What it does in SPlowy.** Crossfade overlaps the end of the track that is
playing with the start of the next one, so the two are briefly heard together.
SPlowy fades the outgoing track down while the incoming track fades up inside
the same overlap window.

Normal track switching is a hard change: one track stops, then the next starts.
Crossfade is not a pause-and-start; it is a deliberate blend of two tracks.

**Why you would use it.** It removes the abrupt edge between songs in a mix, a
party playlist or a long listening session where the silence between tracks
breaks the mood.

**Available on.** Windows and Android. On Windows and Android both, crossfade is
off by default and can be set from Off to 12 seconds.

**How to use it.**

1. Open **Settings**.
2. In the **Audio** section, find **Crossfade**.
3. Choose a length from the list: **Off**, then **1 s** to **12 s** in whole
   seconds.
4. Play music. The setting applies from the next track boundary.

You can also toggle crossfade with **Ctrl + Shift + C** without opening Settings.

**What the lengths mean in practice.**

| Length | How it feels |
| --- | --- |
| **Off** | Tracks change normally, with no overlap. |
| **1–3 s** | A gentle join. Good for albums where you still want each track to start clearly. |
| **4–6 s** | A clear blend. Good for pop, electronic and party playlists. |
| **7–12 s** | A long, slow handover. Good for ambient, DJ-style sets and background listening. |

**Limits and behaviour worth knowing.**

* The change applies at the **next** boundary. The track that is playing now is
  never cut short or restarted.
* Crossfade needs a second audio player running alongside the current one. On
  Windows the audio path supports this. If a build cannot provide it, Settings
  shows the row as unavailable with the reason, instead of offering a length
  that would not work.
* When crossfade is on, it takes precedence over gapless at the track boundary.
  Turn crossfade off to hand the boundary back to gapless.
* **Playlist Manual Mix is separate from this setting.** When a playlist has
  saved Manual Mix transitions on Windows, normal playback of that playlist uses
  the playlist's own saved fade-out/fade-in transitions and does not read or
  change the global Crossfade setting. Other playback keeps the global setting.

### Playlist Manual Mix (Windows)

**What it is.** Manual Mix configures a transition for every boundary in a user
playlist. A playlist with N songs has N−1 independent transitions, and the saved
transitions run automatically during normal playlist playback.

**What it does in SPlowy.** Open a playlist and choose **Mix**. The overview
shows N−1 duration bars, one per adjacent song pair. Select a pair to open the
full-screen editor with Track A (outgoing) and Track B (incoming): artwork,
title, artist, metadata, waveform lanes, independent Fade Out and Fade In
envelopes, an overlap window, a playback-position indicator and a prominent
duration slider. Choose Linear, Equal Power or Pure Track for each side, drag a
track's waveform to set its saved position, and choose a 4, 8 or 16-bar viewport.
**Preview** plays the selected pair through the same transition-plan and
envelope calculations as normal playback. **Save** writes all drafts atomically;
normal playlist playback preloads the next track and executes each saved
transition at its song boundary. Playlist entry identities stay stable across
duplicates, reorder and removal.

**Waveforms and formats.** Transition duration, envelope, position and save
controls work for every supported format (MP3, FLAC, WAV, M4A/AAC, OGG and
others). When real peaks are unavailable, SPlowy shows a clearly labelled
neutral lane and uses the track timeline; it never invents samples. Waveform
extraction runs outside the audio callback and is cached. Precise WAV peaks are
preferred; OGG Vorbis currently uses the labelled fallback.

**Why you would use it.** To shape a playlist as a continuous mix with a
different hand-over at each boundary, without giving every boundary the same
global crossfade length.

**Available on.** Windows only. Android does not show Manual Mix and is not
claimed to support it.

**How to use it.**

1. Open a user playlist (albums are not eligible) and choose **Mix**.
2. Adjust a boundary with its duration slider in the overview, or open it.
3. In the detailed editor, set the duration, Track A Fade Out and Track B Fade
   In curves, optional saved positions and viewport; use **Preview** to listen to
   that pair.
4. Choose **Save**. Start the playlist with its normal Play button; saved
   transitions now execute automatically at each boundary.
5. Changes are stored per playlist and per adjacent entry pair, and survive a
   restart. Playlist rows with no saved transition keep the transition defaults.

**Limits.** Manual Mix is not an N-deck engine and does not overlap more than
the two decks. BPM/bar navigation uses a documented reference when actual BPM is
unavailable. Real hardware listening/soak verification was not performed for
0.3.0.

### Gapless Playback

**What it is.** Gapless playback means one track follows the next **without an
intentional silent gap** between them.

**What it does in SPlowy.** SPlowy prepares the next file before the current one
ends, so playback can move straight from the last sample of one track to the
first sample of the next. Nothing is inserted between the two tracks.

**Why you would use it.** Some music is written as one continuous piece that was
split into separate tracks: live albums, DJ mixes, classical works, concept
albums. With a gap, the join is audible. Without one, the music flows as the
artist intended.

**How to use it.**

1. Open **Settings**.
2. In the **Audio** section, turn on **Gapless playback**.
3. Or press **Ctrl + Shift + G** anywhere in the app.

**Gapless or crossfade?**

This is the difference that matters:

| | **Crossfade** | **Gapless** |
| --- | --- | --- |
| **What happens at the boundary** | The two tracks **overlap**: one fades out while the other fades in | The tracks **join**: no overlap and no added silence |
| **Is anything changed in the music?** | Yes, both tracks are faded | No, the samples simply continue |
| **Best for** | Playlists, mixes, casual listening | Live albums, DJ sets, classical works, concept albums |
| **Typical length** | Off, or 1–12 seconds of overlap | No length to choose |

In short: **crossfade mixes two tracks, gapless joins them.** You can turn both
on, but crossfade wins at the boundary while it is set to a length above Off.

### Equalizer

**What it is.** An equalizer (EQ) changes the balance between low, middle and
high sounds. It does not add new instruments or effects: it turns parts of the
frequency range up or down.

**What a 20-band equalizer means.** The audible range is split into 20 slices,
and each slice has its own control. SPlowy uses AIMP's band layout: 20 bands from
**31.5 Hz** (deep bass) to **22 kHz** (the top of hearing), at 31.5, 43, 63, 87,
125, 175, 250, 350, 500, 700, 1k, 1.4k, 2k, 2.8k, 4k, 5.6k, 8k, 11.2k, 16k and
22 kHz.

More bands means finer control: you can lift the bass without also lifting the
lower mids, or soften a harsh cymbal without dulling the whole treble.

**What a band does.** Each band is a slider in decibels (dB):

* **Above 0 dB** makes that part of the sound louder.
* **Below 0 dB** makes it quieter.
* **At 0 dB** leaves it unchanged.

Every band moves between **−15 dB and +15 dB**. A **preamp** slider, also ±15 dB,
sits ahead of the bands, so a boosted curve has headroom before it starts to
clip.

**Why you would use it.** Headphones that are light on bass, speakers in a bright
room, older recordings that sound thin, or a track that needs less low end late
at night. It is also the fastest way to make one album sound closer to another.

**How to use it.**

1. Open **Settings → Audio → Equalizer**, or press **Ctrl + E**.
2. Turn the **Equalizer** switch on. While it is off, your curve is kept but not
   applied.
3. Pick a **Preset** from the list if you want a starting point. SPlowy includes
   25 AIMP presets: Alternative, Ballad, Classic, Club, Dance, Full Bass, Full
   Bass & Treble, Full Treble, Headphones, Heavy Metal, Hip-Hop, Industrial,
   Jazz, Large hall, Live, Party, Pop, Rap, Reggae, Rock, Ska, Soft, Soft Rock,
   Techno and Vocal.
4. Drag the band sliders to fine-tune. Scroll the band strip sideways if your
   window is narrow.
5. Use the **Preamp** slider if a boosted curve distorts, or if the whole curve
   is too loud.

**Tips.**

* Changing a band after choosing a preset makes the selector read **Custom**.
  That is deliberate: the curve is no longer the preset, so SPlowy stops claiming
  it is.
* Every change applies to the audio that is already playing. Nothing reloads,
  the queue does not move and the position is kept — so you can tune while you
  listen.
* Turn the equalizer off to hear the difference immediately. Your curve stays
  stored either way.
* **Ctrl + Shift + E** toggles the equalizer on and off without opening the page.

**Limit.** There is no "save my own preset" button. A hand-made curve is stored
as your current curve; to keep a second one you would store it as a second
curve — SPlowy offers no named user presets in this version.

### Queue

**What it is.** The queue is the ordered list of what will play next. It is not
the same as your library: it is the current listening run.

**What it does in SPlowy.** Starting playback from a list makes that list the
queue, beginning at the song you chose. The queue then holds the current track
and everything after it. Shuffle and repeat act on this queue, not on the whole
library.

**Why you would use it.** To see what is coming, to skip an item you do not want
right now, or to line up the next few tracks without building a playlist.

**How to use it.**

1. Press **Ctrl + Q**, or use the queue control in the playback bar, to open the
   queue over the current page.
2. Select a row to jump to that song.
3. Use the remove button on a row to take that song out of the queue. It stays
   in your library.
4. For reordering, open the fullscreen player with **F11** and drag a row by its
   handle on the right. The new order is the real play order.

**Tip.** The fullscreen player keeps the queue on screen while you listen, so it
is the better place to rearrange a long run of tracks. The queue dialog is for a
quick look and a quick removal.

### Shuffle and Repeat

**Shuffle** plays the queue in a random order instead of the stored one. In
SPlowy the current track stays first, so turning shuffle on never interrupts
what you are hearing.

**Repeat** controls what happens at the end of the queue:

| Mode | Behaviour |
| --- | --- |
| **Repeat off** | Playback stops after the last track |
| **Repeat one** | The current track plays again |
| **Repeat all** | The queue wraps around to the first track |

**Why you would use them.** Shuffle for rediscovering a large library; repeat one
while learning a song; repeat all for a playlist that should keep going.

**How to use them.** Both controls sit in the playback bar and in the fullscreen
player. **Ctrl + Shift + S** toggles shuffle, **Ctrl + Shift + R** cycles repeat
off → all → one. Your choice is remembered for the next session.

### The playback bar (mini-player)

**What it is.** A compact bar along the bottom of the window that keeps the
current track and its controls available on every screen.

**What it does in SPlowy.** It shows the cover, title and artist on the left, the
transport in the middle (shuffle, previous, play/pause, next, repeat) with the
progress bar underneath, and a fullscreen button on the far right. It stays
visible on Home, Search, Library, Playlists, Settings and on the pages you open
from them. It appears only when something is queued.

**Why you would use it.** You can keep browsing the library or changing settings
without losing the controls or the current song.

**How to use it.** Use the buttons directly. Drag the progress line to seek. Use
the expand button on the right to open the fullscreen player.

**Tip.** The bar is transport only. Selecting the title does not open a separate
page; the fullscreen player is the large view.

### Fullscreen Player

**What it is.** A full-window view of the current track, built for listening
rather than browsing.

**What it does in SPlowy.** It fills the screen with large artwork, the title and
artist, the transport controls and the progress bar on the left, and the live
queue on the right. The background is either a blurred version of the current
cover or a colour taken from the cover. **Esc** closes it.

It is a view of the same playback session, not a second player: the sound, the
queue and the position are shared with the playback bar.

**Why you would use it.** For a large cover on a second screen, for reading the
queue without leaving the music, or simply to get the interface out of the way.

**How to use it.**

1. Start a track.
2. Press **F11**, or use the expand button at the right of the playback bar.
3. Use the controls under the artwork to play, pause, skip, change repeat or
   shuffle.
4. Rearrange the queue on the right: drag a row by its handle.
5. Choose **Blurred artwork** or **Artwork colour** at the bottom left to change
   the backdrop.
6. Press **Esc**, or the exit button in the queue header, to return.

<img src="media/screenshots/fullscreen-player.png" alt="The SPlowy fullscreen player with large artwork and controls on the left and the queue on the right" width="900">

*The fullscreen player: artwork, transport and progress on the left, the live
queue on the right.*

**Tip.** The backdrop choice applies to the fullscreen player only. Your nine-colour
app palette is separate and is set in Settings.

---

## B. Music library 📚

### Sources

**What it is.** A source is a folder, or a single file, that SPlowy watches. It
holds the location, nothing else.

**What it does in SPlowy.** Adding a source starts a scan. SPlowy reads the audio
files it finds, stores tags and covers in its own database, and plays the files
where they are. The files are referenced in place: nothing is copied into a
managed library folder.

**Why you would use it.** It is how music gets into SPlowy. You can keep one big
source for your whole collection, or separate sources per drive, per artist or
per project, and disable the ones you do not want scanned right now.

**How to use it.**

1. Open **Library → Sources**.
2. Select **Add source** at the top right.
3. Choose one of the three options:
   * **Choose music folder** — the Windows folder picker. Subfolders are
     included.
   * **Choose music files** — select one or more files; each becomes its own
     source.
   * **Enter a path** — type a folder or a file path, for example
     `C:\Music\Live Recordings`.
4. Wait for the scan. The row shows progress, then a track count and the time of
   the last scan.

The row menu offers **Scan now**, **Disable** or **Enable**, **Pin to library**
or **Unpin**, and **Remove**. Removing a source forgets it and its index entries;
the music files are not touched.

**Tips.**

* A source can be shown as a list or as a grid. The switch is at the top right of
  the section, and your choice is remembered.
* A single-file source is one song, so its menu can also add that song straight
  to a playlist or album.
* Supported files: `mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus`,
  `wav`. `.aac` plays but its tags are not read.
* A network share must be connected and signed in through Windows before SPlowy
  can read it.

### Songs

**What it is.** One list of every track SPlowy has indexed from all your enabled
sources.

**What it does in SPlowy.** Each row shows the cover, title and an
"artist · album · genre" line, plus a menu with **Add to playlist** and **Add to
album**. Above the list there is a search field, a sort control and a genre
filter. Rows can be selected, one at a time or all at once with **Ctrl + A**, so
several songs can be added in one go.

**Why you would use it.** It is the fastest way to answer "do I have this song?",
to sort by artist or by when you added something, and to load tracks into a
playlist or an album.

**How to use it.**

1. Open **Library → Songs**.
2. Type in the search field to narrow the list, or choose a genre from the
   filter.
3. Change the sort order if you want Title, Artist, Album, Genre or Recently
   added.
4. Select a song to play it. The visible list becomes the queue.
5. Use a row's menu to add it to a playlist or album.

**Tip.** Playing a row uses the current filtered and sorted list, so you can
build a listening run by filtering first.

### Albums

**What it is.** In SPlowy, an album is **a collection you create**. It is not
read from file tags and it is not generated automatically.

**What it does in SPlowy.** You name it, choose its artwork and add tracks from
your library. Albums appear in **Library → Albums** and on **Home**, and they can
be pinned, shown as a list or grid, renamed, given new artwork, have the artwork
removed, or deleted without touching any music file.

**Why you would use it.** File tags often do not match how you think about your
music: a soundtrack spread over several folders, a best-of, a live set, a mood
collection, or the same song in two different versions. Your own albums let you
group music on your terms.

**How to use it.**

1. Open **Library → Albums**.
2. Select **New album** and type a name.
3. Open the album and select **Add songs** to choose tracks from the library.
4. Use the album menu for **Rename**, **Change artwork** or **Remove artwork**.
5. Play the album to queue its tracks in order.

**Tips.**

* **Change artwork** opens a Windows file picker. The image is copied into
  SPlowy's artwork cache; your original file is not changed.
* Removing a track from an album removes it only from that album. The song stays
  in the library.
* Albums and playlists are different: an album is a collection with a name and
  cover art, a playlist is a running order you can drag into shape. Use albums
  for grouping, playlists for sequencing.

### Search

**What it is.** One field that searches your whole library at once.

**What it does in SPlowy.** It matches your text against **Title**, **Artist**,
**Album** and **Genre**. Matching ignores case and accents, so `bjork` finds
`Björk`. Results update as you type, and each result can be played or added to a
playlist or an album.

**Why you would use it.** It is faster than browsing when you already know what
you want, and it works the same way for a misspelled artist or a genre you only
half remember.

**How to use it.**

1. Open **Search** in the sidebar, or press **Ctrl + F** to jump to the field.
2. Type part of a title, artist, album or genre.
3. Select a result to play it, or use its menu to add it somewhere.

**Tip.** An empty search shows the library again. In **Library → Songs** the
search field combines with the sort order and the genre filter, so you can look
for something within one genre only.

### Missing music files

**What it does in SPlowy.** When a scan cannot find a file it indexed before, the
track is marked **missing**. It is not deleted, and it stays in your playlists,
albums and history. The source row shows how many tracks are missing. If the file
comes back, the next scan **relinks** it in place, with the same place in your
playlists.

If you try to play a missing track, SPlowy shows a message such as "… has no
readable audio file." instead of failing silently.

**Why you would use it.** External drives, network shares and reorganised folders
all cause this. Marking rather than deleting is what keeps a library rebuildable
instead of destructive.

**How to use it.**

1. Reconnect the drive or share, or move the files back.
2. Press **F5**, or open the source's menu and choose **Scan now**.
3. Check the missing count on the source row; it drops as files are found again.

**Tip.** A cancelled or failed scan marks nothing missing, because the walk never
finished. Only a completed scan can decide that a file is gone.

### Optional online identification

**What it is.** An optional lookup that matches a track against **MusicBrainz**
and can fetch a cover from the **Cover Art Archive**.

**What it does in SPlowy.** It is off by default. When you turn it on in
**Settings → Library → Identify tracks online**, SPlowy can send the Title,
Artist and Album already shown on screen and store the identifiers and an
optional cover it gets back. **Identify unmatched tracks** runs one pass over the
tracks that have not been looked up yet.

**Why you would use it.** Files ripped without tags, or with incomplete ones, can
gain a stable identity and often a cover.

**How to use it.**

1. Open **Settings → Library**.
2. Turn on **Identify tracks online**.
3. Select **Identify unmatched tracks** and wait for the result message.

**What it never does.** It does not send audio, file names, paths, file size,
codec, bitrate or play history. It does not overwrite your embedded tags or
embedded artwork, and an uncertain match is left unresolved rather than guessed.
See [PRIVACY.md](PRIVACY.md).

**Tip.** Identification needs a network connection. Everything else in SPlowy
works without one.

---

## C. Playlists 📋

**What it is.** A playlist is a named running order of songs from your library.
The songs stay where they are; the playlist stores only their order.

**What it does in SPlowy.** Playlists appear on **Home** and on the **Playlists**
page, each with a name, a track count, optional artwork and an optional
description. Playing a playlist makes it the queue.

**Why you would use it.** For a sequence: a party, a workout, a commute, a
carefully ordered "best of". Order matters in a playlist, which is why you can
drag rows into place.

**Create a playlist.**

1. Open **Playlists** in the sidebar.
2. Select **New playlist**.
3. Type a name and confirm.

**Add songs.**

* From **Library → Songs**, use a row's menu and choose **Add to playlist**.
* From inside a playlist, select **Add songs** and pick tracks from the library.
* From a source menu, a single-file source can be added directly.

**Remove songs.** Open the three-dot menu on a row inside the playlist and choose
**Remove from playlist**. The song is removed from that playlist only and stays
in your library. The audio file is never deleted.

**Edit song metadata (Windows only).**

**What it is.** A small editor for one song's title, artist, genre and cover
art, opened from a playlist row.

**What it does in SPlowy.** The row menu on Windows has **Edit metadata** and
**Remove from playlist**. **Edit metadata** opens an editor with the song's
current title, artist, genre and embedded cover. When you choose **Save
changes**, SPlowy writes the new values into the audio file itself and updates
the library. The audio is not re-encoded, and other tags (such as album or
comment) are kept. Title is required; artist and genre can be cleared to remove
them from the file. The cover must be a JPG or PNG image up to 8 MB.

**Why you would use it.** To fix a misspelled title, add a missing genre or
replace a wrong cover without another tag editor.

**How to use it.**

1. Open a playlist and open the three-dot menu on a song row.
2. Choose **Edit metadata**.
3. Change the title, artist, genre, or choose a new cover image.
4. Choose **Save changes**. SPlowy shows a saving state, writes the file safely
   and closes the editor. If you try to close with unsaved changes, SPlowy asks
   before discarding them.

**Supported formats:** MP3 (ID3v2.3 and ID3v2.4), FLAC, M4A/M4B and WAV. OGG,
OGA, Opus, AAC and MP3 files with old ID3v2.2 tags show a clear message and
cannot be edited. Android does not have this editor.

**Reorder tracks.** Drag a row up or down inside the playlist. The new order is
saved as the playlist's stored order.

**Rename, describe and illustrate.**

1. Open the playlist menu (the three dots on its row or in its header).
2. Choose **Rename** to change the name.
3. Choose **Edit description** to add or change a note about the playlist.
4. Choose **Change artwork** to pick an image with the Windows file picker. The
   image is copied into SPlowy's artwork cache; your original stays as it is.
5. Choose **Remove artwork** to go back to the default tile.

**Delete a playlist.** Choose **Delete** in the menu and confirm. The playlist
goes; the songs and files stay.

**Tips.**

* **Shuffle** inside a playlist starts it in a random order without changing the
  stored order.
* A playlist can be pinned to the library, and shown as a list or as a grid.

---

## D. Appearance and personalization 🎨

**Nine themes.** SPlowy has nine accent palettes: green, blue, purple, pink, red,
orange, yellow, teal and cyan. **Green is the default** and matches the logo.
Each palette is generated for both light and dark, so text and controls keep
their contrast.

**How to change the theme.**

1. Open **Settings**.
2. In **Appearance**, find **Palette**.
3. Select a colour swatch. The change applies at once.

**Light and dark.** SPlowy is dark by default. **Follow system theme** makes it
use the light or dark preference of Windows instead. It is off by default.

**Custom artwork.** Playlists and albums can both have your own cover image,
chosen from a file with the Windows picker and copied into SPlowy's artwork cache.
You can remove it again at any time.

**Playlist descriptions.** Every playlist can carry a short description, useful
when a name alone does not explain the order.

**What does not exist.** There is no colour picker, no custom theme file and no
plugin system. The nine accents are the whole set, and they tint an otherwise
neutral interface.

---

## E. Keyboard shortcuts ⌨️ (Windows)

**Platform.** Keyboard shortcuts are a Windows feature. Android is driven by
touch controls and the system media buttons; the shortcut page in Settings is
designed for a physical keyboard.

**Why shortcuts help.** Playback, page changes and audio modes are a key press
away, without reaching for the mouse or leaving the screen you are on.

**What SPlowy offers.** Every action has a default key, every key can be changed,
and SPlowy checks for conflicts before it accepts a new one. Defaults include
**Space** for play/pause, **Ctrl + Right** for next, **Ctrl + Q** for the queue,
**Ctrl + 1…5** for the five pages, **F11** for the fullscreen player and
**Ctrl + /** for the shortcut list.

**How to use it.**

1. Press **Ctrl + /**, or open **Settings → Keyboard shortcuts**.
2. Find an action by scrolling, or search by action name, category or key.
3. Select the row and press the combination you want.
4. Select **Save**. If another action already uses that key, SPlowy names it and
   does not apply the change.
5. Use the reset button on a row, or **Reset all**, to return to the defaults.

**Notes.**

* Shortcuts work only while SPlowy has focus. Nothing is registered
  system-wide, so SPlowy never takes a key from another app.
* In a text field, the keys the field needs — Space, Ctrl + A, the arrow
  combinations — stay with the field.
* **Esc** is shared deliberately by "close dialog" and "exit fullscreen player".

The complete table is in [KEYBOARD_SHORTCUTS.md](KEYBOARD_SHORTCUTS.md).

---

## F. Settings ⚙️

Settings is a single page with five sections.

### Appearance

| Setting | What it does |
| --- | --- |
| **Palette** | Nine accent colours; green is the default |
| **Follow system theme** | Uses the system light or dark preference; off by default |

### Audio

The section starts with a panel that lists what the current audio path supports,
and gives the reason for anything it cannot do. Then:

| Setting | What it does |
| --- | --- |
| **Gapless playback** | Prepares the next track so it follows without a cut |
| **Crossfade** | Off, or 1–12 seconds of overlap at the next track boundary |
| **Equalizer** | Opens the 20-band equalizer page |
| **Volume** | Playback volume for this session, 0–100% |

### Library

| Setting | What it does |
| --- | --- |
| **Scan sources on launch** | Runs an incremental scan of enabled sources when SPlowy starts |
| **Identify tracks online** | Opts in to MusicBrainz matching and Cover Art Archive covers |
| **Identify unmatched tracks** | Runs one identification pass; needs the switch above |
| **Write tags to files** | Shown as unavailable. Manual editing on Windows uses **Edit metadata** in a playlist row |

### Keyboard

| Setting | What it does |
| --- | --- |
| **Keyboard shortcuts** | Opens the full list; every key can be changed or reset |

### About

Shows the version (`0.3.0 (build 8)` on Windows and Android), a short statement that SPlowy is a local
library first, and a short statement that nothing leaves the device unless you
turn on online identification.

Settings are stored in the library database, not in the Windows registry, so on
Windows they survive an update and a reinstall. On Android they stay across
updates installed over the existing app and are removed when you uninstall it. The full reference, with defaults, is in
[USER_MANUAL.md](USER_MANUAL.md#17-settings-reference).

---

### Background playback and system controls (Android)

**What it is.** On Android, SPlowy keeps playing when you leave the app, lock the
screen or turn the screen off. The system shows a media notification and
lock-screen controls.

**What it does in SPlowy.** A media notification shows the current cover, title
and artist, with previous, play/pause and next controls. The same controls
appear on the lock screen and on the media panel. Headphone and Bluetooth media
buttons control playback while the app is running and the media session is
active. Audio pauses when another app takes over sound (a call, a video, a voice
assistant) and resumes when the interruption ends unless the other app keeps the
focus. A short notification sound ducks SPlowy's volume briefly instead of
pausing it. Unplugging headphones pauses playback, as Android apps are expected
to do.

**Why you would use it.** You can put the phone in your pocket and keep
listening, or pause and skip from your headphones without unlocking the phone.

**How to use it.** Start playing a song, then press Home or lock the screen. Pull
down the notification shade to see the media notification.

**Android 13 and later:** Android asks for notification permission the first
time you start playback. Allow it to see the media notification. If you deny it,
playback still works without the notification. You can change it later in
**Settings → Apps → SPlowy → Notifications**.

**Windows:** background playback, Windows media keys and system media controls
are **not** supported. Closing the window stops playback.

**Verified or not.** On Android, background playback, the media notification,
notification buttons, media-key events and audio focus were exercised in the
Android emulator used during development (Android 12, API 32). Behaviour on a
physical phone — particularly Bluetooth headsets, lock-screen rendering and
screen-off playback — was not tested on real hardware before this release.

## G. What SPlowy does not do

These are real limits of the current releases, not a list of promises.

### Both platforms

* **No iPhone, iPad, macOS, Linux or web version.** Available for Windows PC
  and Android only.
* **No automatic tag writing.** SPlowy does not rewrite tags on its own. On
  Windows, a song's tags change only when you use **Edit metadata** in a
  playlist and save. Android does not edit tags.
* **No acoustic fingerprinting.** Online identification matches by text.
* **No named user equalizer presets.** You can build a curve, but not save it
  under your own preset name.
* **Manual Mix is Windows only.** Android playlists do not have the Manual Mix
  editor or saved per-pair transitions.
* **No "Liked songs" screen.** Liked tracks are stored but not shown.
* **No duplicate finder, conversion or CD ripping.**
* **No cloud library, account, sync or sharing.**
* **No automatic updates.**
* **No MediaStore scanning on Android.** Android music is added through the
  system file picker (Storage Access Framework).

### Windows only

* **No background playback.** Closing the window ends playback.
* **Manual Mix is available on Windows only.** It is not an Android feature.
* **No Windows media keys or system media controls.**
* **No output-device picker.** SPlowy uses the Windows default output device.
* **Android is driven by touch and system media buttons:** the keyboard
  shortcut page is designed for a physical keyboard.

### Android only

* **No keyboard shortcuts.** Android uses touch controls and system media
  buttons.
* **Use the Android file picker for music.** The **Enter a path** option exists, but Android 10 and later can block plain file paths in shared storage; the folder and file pickers are the reliable way to add music.

## H. How these descriptions were checked

Every feature above was checked against the SPlowy source code: the screens,
their controls, the settings they write and the constants behind them, such as
the 20 equalizer bands, the 25 presets, the ±15 dB range and the crossfade
lengths. The Android features were also exercised on an Android 12 emulator
(API 32): playback, queue, playlists, equalizer, 12-second crossfade, gapless
playback, audio focus, media buttons, notification controls and background
playback.

The promotional screenshots in this repository were taken from the running
Windows app. Where an Android behaviour could not be verified on hardware —
physical Bluetooth headsets and headphone buttons, real lock-screen rendering,
screen-off playback and the Android 13+ notification permission prompt — this
page says so instead of claiming it.

If something behaves differently from this page, that is a bug. Report it in
[Issues](../../issues) with your version, your platform and the steps that show
the problem.
