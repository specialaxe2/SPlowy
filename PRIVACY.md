# SPlowy — privacy

**SPlowy is currently available exclusively for Windows PC.**

SPlowy is a local-first application. This page states exactly what stays on your
PC and what can leave it.

## Summary

* No account and no sign-in.
* No telemetry, analytics, crash reporting or usage tracking.
* No advertising and no advertising identifiers.
* No cloud library, no sync and no sharing.
* Your music is never uploaded.
* The only network requests are the optional online identification lookups you
  turn on yourself.

## What SPlowy stores on your PC

| Data | Location | Why |
| --- | --- | --- |
| Library database | `Documents\slowy.sqlite` | Tracks, playlists, albums, settings, play history |
| Artwork cache | `Documents\SPlowy\artwork\` | Embedded covers, external covers and artwork you set |
| Migration receipt | `Documents\SPlowy\data-migration.json` | Records a one-time artwork copy from an older build |

Your music files are only referenced. SPlowy does not read them into the library
database and does not copy them.

The database is not encrypted. Anyone with access to your Windows user account
and that folder can read it. Use Windows account permissions or full-disk
encryption if that matters to you.

## What leaves your PC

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
* any identifier of you, your PC or your SPlowy installation.

The request format has no field for those values, so they cannot be included by
accident.

### What identification changes

* It can add MusicBrainz identifiers to the local record.
* It can add a cover image to the local artwork cache.
* It cannot change your embedded Title, Artist, Album or Genre.
* It cannot replace a cover embedded in a file.
* It does not write anything into your music files.

### Rate and identity

Requests are sent at the documented MusicBrainz rate (about one request per
second), with SPlowy named as the client in the request header. No API key,
account or personal detail is used.

### Turning it off

Switch **Identify tracks online** off. Nothing is sent from then on. Music that
was already identified keeps its local result. Offline playback is unaffected in
every case.

## Network use in other situations

SPlowy does not check for updates. It does not download anything on its own. There
is no remote configuration, no feature flag service and no licence check.

The application contains no third-party advertising or analytics code.

## Children and sensitive data

SPlowy collects no personal data, so it holds none about children or anyone else.
The library it builds is your own file list, stored locally.

## Your control over the data

* **Back up:** with SPlowy closed, copy `Documents\slowy.sqlite` and
  `Documents\SPlowy\`.
* **Delete the library:** close SPlowy, then delete those two items. Your music
  is not affected.
* **Uninstall:** removes the app only. The database, artwork and music remain.

## Changes to this statement

If a future version adds a network feature, it will be documented here and in the
release notes before it ships, and it will be off by default unless it is needed
to use the app. SPlowy does not promise regular updates; this page describes the
current version, not a promised future one.

## Contact

Questions about privacy: open an issue in
[Issues](../../issues). Do not include personal information in a public issue.
