# SPlowy — frequently asked questions

**SPlowy is currently available exclusively for Windows PC.**

## Download and platforms

### Is there a download yet?

Not yet. **SPlowy is currently available only for Windows PC. The first public
release, version 0.1.0 (build 6), is in final preparation.**

The download is one Windows installer, `SPlowy_Setup_0.1.0_x64.exe` (about 16 MB,
x64). It needs no administrator rights.

The official page is
<https://github.com/specialaxe2/SPlowy-Downloads/releases>. The release is not
published yet, so nothing is downloadable there until it is, and this repository
does not contain an installer.

**Will Windows warn me when I install it?**
The installer has no code signature yet, so SmartScreen can show "Windows
protected your PC" with **Unknown publisher**. Choose **More info**, then **Run
anyway**. The SHA-256 checksum in the release notes lets you check that the file
is the published one.

### Is there an Android or iPhone version?

No. There is no Android version, no iOS version and no mobile version of any
kind. None is announced and no release date exists.

### Is there a macOS or Linux version?

No. SPlowy is a Windows PC application. There is no macOS version, no Linux
version and no web version. None is announced.

### Will there be other platforms later?

Unknown. This project does not announce future platforms and does not publish
dates. Do not plan around a mobile or macOS release.

### Can I use SPlowy on Windows 7, 8 or 8.1?

No. SPlowy needs Windows 10 version 2004 (build 19041) or later, or Windows 11,
on a 64-bit PC. See [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md).

### Does SPlowy run on ARM Windows or 32-bit Windows?

No. Only x64 Windows is supported.

## Money and licensing

### Do I need to pay to use SPlowy?

No. **SPlowy is free to use and will stay free.** It needs no account and no
subscription. Voluntary contributions are optional and buy nothing.

### Is SPlowy open source?

No. **SPlowy is not open source.** The application's source code is not
published. This repository holds documentation and download information only.

### Can I donate?

Voluntary contributions are welcome. They are genuinely optional and buy no
features, no priority support and no influence over the roadmap. There is no
subscription and nothing is tax-deductible. No payment page is published yet;
[SUPPORT.md](SUPPORT.md) will name it if one exists.

### Is SPlowy really free?

Yes. SPlowy is free to use, with no account, no subscription and no adverts. It is
intended to stay that way.

### Does the project promise regular updates?

No. There is no update schedule, no monthly build and no promised date for the
next version. See [RELEASES.md](RELEASES.md).

## Your music

### Does SPlowy copy or move my music?

No. SPlowy references files where they are. It does not copy, move, rename,
rewrite or delete them.

### Does SPlowy change my tags?

No. Tags are read only. The "Write tags to files" setting is shown as
unavailable.

### What file types does SPlowy play?

`mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus`, `wav`.

`.aac` files play, but their tags are not read, so they stay untagged.

### Where does SPlowy keep its library?

In `Documents\slowy.sqlite`, with artwork in `Documents\SPlowy\artwork\`. See
[USER_MANUAL.md](USER_MANUAL.md#19-where-your-data-lives).

### Can I move my library to another PC?

Yes, in principle: with SPlowy closed, copy `Documents\slowy.sqlite` and
`Documents\SPlowy\` to the same paths on the other PC. The database stores the
paths of your music as they were on the first PC, so if the files live somewhere
else on the new PC, expect to rescan or relink them. This has not been tested
across two PCs for the public build.

### What happens if I delete a music file?

The next scan marks its track as missing. The track is not removed from playlists
or history. If the file returns, SPlowy relinks it in place.

### Does SPlowy work with a network share or an external drive?

It can reference files on either, in place. If the drive or share is not
connected at startup, those tracks are reported as missing rather than deleted.
Very large network shares can make scans slow.

## Privacy

### Does SPlowy send my data anywhere?

No, not by default. There is no telemetry and no account. The only network use is
optional online identification, which you must turn on, and which sends only
Title, Artist and Album. See [PRIVACY.md](PRIVACY.md).

### Do I need internet to use SPlowy?

No. It installs, scans and plays music offline.

### Does SPlowy show ads?

No.

## Features

### Why is "Write tags to files" greyed out?

Because tag writing is not implemented. SPlowy reads tags and never writes them.

### Why are gapless playback, crossfade and the equalizer available?

Because the Windows audio path supports them, and they have been exercised on the
development machine. They are not claimed on other platforms — there are no other
platforms.

### Can SPlowy keep playing when the window is closed?

No. Background playback and Windows media keys are not supported in this version.
Closing the window ends playback.

### Can I choose the output device?

No. SPlowy uses the Windows default audio output.

### Are there links to other platforms or store badges?

No. SPlowy is Windows only, and this repository shows only that.

## Problems

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for installation problems, missing
tracks, no sound, slow scans and error messages.

## Support

See [SUPPORT.md](SUPPORT.md). Support is best effort by one developer, with no
response guarantee.
