# SPlowy — privacy

SPlowy is available for **Windows PC** and **Android**. SPlowy is a local-first
application. This page states exactly what stays on your device and what can
leave it.

## Summary

* No account and no sign-in.
* No telemetry, analytics, crash reporting or usage tracking.
* No advertising and no advertising identifiers.
* No cloud library, no sync and no sharing.
* Your music is never uploaded.
* The only network requests are the optional online identification lookups you
  turn on yourself.

## What SPlowy stores on your device

### Windows

| Data | Location | Why |
| --- | --- | --- |
| Library database | `Documents\slowy.sqlite` | Tracks, playlists, albums, settings, play history |
| Artwork cache | `Documents\SPlowy\artwork\` | Embedded covers, external covers and artwork you set |
| Migration receipt | `Documents\SPlowy\data-migration.json` | Records a one-time artwork copy from an older build |

### Android

| Data | Location | Why |
| --- | --- | --- |
| Library database | App private storage | Tracks, playlists, albums, settings, play history |
| Artwork cache | App private storage | Embedded covers, external covers and artwork you set |

On Android, the app also stores the permission you granted to the folder or
files you picked in the Android file picker, so it can find your music after a
restart. Android manages this permission; you can remove it in Android settings.

Your music files are only referenced. SPlowy does not read them into the library
database and does not copy them.

The database is not encrypted. Anyone with access to your Windows user account
and that folder, or to your unlocked Android device, can read it. Use Windows
account permissions, full-disk encryption or Android's screen lock if that
matters to you.

On Android, uninstalling SPlowy removes the library database, playlists,
settings and artwork cache. Your music files stay where they are.

## What leaves your device

Nothing, unless you turn on **Settings → Library → Identify tracks online**, or
you choose to identify a single track.

When identification runs, SPlowy contacts:

* **MusicBrainz** — to match a recording by text;
* **Cover Art Archive** — to fetch a cover for a matched release, when the track
  has no embedded cover.

### Exactly what is sent

* **Title**
* **Artist**
* **Album**, when the track has one

### What is never sent

* audio, or any part of a file;
* the file name or file path;
* file size, codec, bitrate or duration;
* your play history, play counts or listening times;
* any identifier of you, your device or your SPlowy installation.

The request format has no field for those values, so they cannot be included by
accident.

### What identification changes

* It can add MusicBrainz identifiers to the local record.
* It can add a cover image to the local artwork cache.
* It cannot change your embedded Title, Artist, Album or Genre.
* It cannot replace a cover embedded in a file.
* It does not write anything into your music files.

### Rate and identity

Requests are sent at the documented MusicBrainz rate of about one per second.
The request identifies the app with the User-Agent `SPlowy/0.2.0
(https://github.com/specialaxe2/SPlowy)`. It does not include a device ID,
account or installation ID.

## Permissions

### Windows

The Windows app package needs the SPlowy Development certificate trusted once by
an administrator, and installs no background service. SPlowy opens the network
only when online identification is on. On Windows, changing song metadata
writes only to the audio file you choose in **Edit metadata**.

### Android

| Permission | Why SPlowy asks for it |
| --- | --- |
| `INTERNET` | Optional online identification (MusicBrainz and Cover Art Archive). SPlowy works fully offline. |
| `WAKE_LOCK` | Keeps the processor awake while music is playing in the background. |
| `FOREGROUND_SERVICE`, `FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Lets the playback service keep running off-screen with a media notification. |
| `POST_NOTIFICATIONS` (Android 13 and later) | Shows the media notification. Asked once when playback first starts. If you deny it, playback still works. |

SPlowy does **not** ask for storage, location, contacts, camera, microphone or
account permission. Music folder access is granted per folder through the
Android system file picker (Storage Access Framework), not through a broad
storage permission.

## Related documents

* [INSTALLATION.md](INSTALLATION.md)
* [SUPPORT.md](SUPPORT.md)
* [USER_MANUAL.md](USER_MANUAL.md)
