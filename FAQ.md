# SPlowy — frequently asked questions

SPlowy is available for **Windows PC** and **Android**.

## Download and platforms

### Where do I download SPlowy?

From the official releases page only:

**<https://github.com/specialaxe2/SPlowy/releases>**

* **Windows PC:** `SPlowy_0.3.0.8_x64.msix` (19.5 MB, x64), or the
  `SPlowy_Setup_0.3.0_x64.exe` installer, from release **v0.3.0**. The older
  `SPlowy_0.2.0.7_x64.msix` and `SPlowy_Setup_0.1.0_x64.exe` installers stay
  available on their previous releases.
* **Android:** an APK from release **v0.3.0**, version 0.3.0 (build 8).
  Use `SPlowy_0.3.0_android-arm64-v8a.apk` on almost every phone, or
  `SPlowy_0.3.0_android-universal.apk` if you are not sure which file your device needs.

The release notes list the size and SHA-256 checksum of every file.

### Will Windows warn me when I install it?

The Windows package is signed with the self-signed **SPlowy Development**
certificate (`CN=SPlowy Development`). Windows installs the package only when
that certificate is trusted in `LocalMachine\TrustedPeople`. An administrator
must add the public `SPlowy-Development.cer` there once. See
[INSTALLATION.md](INSTALLATION.md#windows-installation).

The older 0.1.0 installer is not signed, so SmartScreen can show "Windows
protected your PC" for that file.

### Will Android warn me when I install the APK?

Yes. SPlowy is not on Google Play, so Android requires you to allow installation
from the browser or file manager you used to download the APK. Android may also
show a Play Protect warning. Allow the install only after you checked that the
file came from the official releases page and its SHA-256 matches the release
notes. Do not disable Google Play Protect. See
[INSTALLATION.md](INSTALLATION.md#android-installation).

### Is there an iPhone or iPad version?

No. There is no iOS or iPadOS version and none is announced.

### Is there a macOS or Linux version?

No. SPlowy is available for Windows PC and Android only. There is no macOS
version, no Linux version and no web version.

### Will there be other platforms later?

Unknown. This project does not announce future platforms and does not publish
dates.

### Can I use SPlowy on Windows 7, 8 or 8.1?

No. SPlowy needs Windows 10 version 2004 (build 19041) or later, or Windows 11,
on a 64-bit PC. See [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md).

### Does SPlowy run on ARM Windows or 32-bit Windows?

No. Only x64 Windows is supported.

### Which Android versions does SPlowy support?

Android 7.0 (API 24) or later. The APK targets Android SDK 36. It is built for
arm64-v8a, armeabi-v7a and x86_64; the universal APK includes all three.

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

### Does the project promise regular updates?

No. There is no update schedule, no monthly build and no promised date for the
next version. See [RELEASES.md](RELEASES.md).

## Your music

### Does SPlowy copy or move my music?

No. SPlowy references files where they are. It does not copy, move, rename or
delete them. The one exception is the Windows metadata editor: when you choose
**Edit metadata** and save, SPlowy writes the new title, artist, genre and
cover into that audio file.

On Android, SPlowy reads the folder or files you pick with the Android file
picker. It keeps that permission across restarts so it can find your music
again. It does not scan your whole storage.

### Does SPlowy change my tags?

Only when you ask. On Windows, a playlist row's three-dot menu has **Edit
metadata**. Saving there writes the title, artist, genre and cover you entered
into the audio file. The audio is not re-encoded and other tags are kept. The
"Write tags to files" setting is still shown as unavailable; manual editing
uses the **Edit metadata** menu instead. Android does not write tags.

### What file types does SPlowy play?

`mp3`, `flac`, `m4a`, `m4b`, `aac`, `ogg`, `oga`, `opus`, `wav` on both Windows
and Android. `.aac` files play, but their tags are not read, so they stay
untagged.

### Where does SPlowy keep its library?

* **Windows:** `Documents\slowy.sqlite`, with artwork in
  `Documents\SPlowy\artwork\`.
* **Android:** in the app's private storage. Android removes it when you
  uninstall the app.

See [USER_MANUAL.md](USER_MANUAL.md#19-where-your-data-lives).

### What happens if I delete or move a music file?

The next scan marks its track as missing. The track is not removed from
playlists or history. If the file returns, SPlowy relinks it in place. On
Android, if you remove the folder permission, the tracks from that folder are
shown as missing until you add the folder again.

### Does SPlowy work with a network share or an external drive?

On Windows it can reference files on either, in place. If the drive or share is
not connected at startup, those tracks are reported as missing rather than
deleted.

On Android, use the system picker to choose a folder on the device or on
supported external storage. Very large folders can make scans slow.

## Privacy

### Does SPlowy send my data anywhere?

No, not by default. There is no telemetry and no account. The only network use is
optional online identification, which you must turn on, and which sends only
Title, Artist and Album. See [PRIVACY.md](PRIVACY.md).

### Do I need internet to use SPlowy?

No. It installs, scans and plays music offline. On Android, SPlowy asks for the
internet permission for the optional online identification feature, and it does
not use the network otherwise.

### Does SPlowy show ads?

No.

## Features

### Why is "Write tags to files" greyed out?

That automatic setting is not implemented. On Windows, manual editing is done
explicitly from a playlist row: open the three-dot menu and choose **Edit
metadata**. Android does not edit tags.

### What is Manual Mix?

Manual Mix is a playlist transition editor in the **Windows** version. Open a
playlist, select **Mix**, and each boundary between two neighbouring songs gets
its own saved transition. You can set the transition duration, choose an
outgoing fade-out curve for Track A and an incoming fade-in curve for Track B
(Linear, Equal Power or Pure Track), and drag each track's waveform position.
Preview plays one boundary; **Save** makes normal playlist playback use every
saved transition at the correct song boundaries. Manual Mix is separate from the
global Crossfade setting. It is **not available on Android**.

### Do gapless playback, crossfade and the equalizer work on Android?

Yes. Android has the 20-band equalizer (with 25 presets and a preamp), crossfade
(off, or 1–12 seconds) and gapless playback. Windows has the same three
features.

### Can SPlowy keep playing in the background?

* **Android:** yes. Playback continues when you leave the app or lock the
  screen. A media notification and lock-screen controls show the current track
  with previous, play/pause and next. Headphone and Bluetooth media buttons
  work, and audio pauses for calls and other apps that take over sound.
* **Windows:** no. Background playback and Windows media keys are not supported.
  Closing the window ends playback.

### Can I choose the output device?

* **Windows:** no. SPlowy uses the Windows default audio output.
* **Android:** SPlowy uses the device's current audio output. Change the output
  with Android's own sound settings or your headphones/Bluetooth connection.

### Are there Android screenshots in this repository?

This repository includes real screenshots of the running Windows app. Any
Android screenshot here is captured from the real Android app; no mock-ups are
used.

### Are there links to other platforms or store badges?

No. SPlowy is available for Windows and Android only, and this repository shows
only those.

## Problems

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md) for installation problems, missing
tracks, no sound, slow scans and error messages.

## Support

See [SUPPORT.md](SUPPORT.md). Support is best effort by one developer, with no
response guarantee.
