# Installing, updating and removing SPlowy

SPlowy is available for **Windows PC** and **Android**.

The only official download location is:

**<https://github.com/specialaxe2/SPlowy/releases>**

Do not download SPlowy from a file-sharing site, a mirror or a search advert. A
build from an unknown source can be changed by someone else.

- [Windows installation](#windows-installation)
- [Android installation](#android-installation)

Check [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md) for the full requirements
of each platform. You do not need an account, a subscription or an internet
connection. SPlowy is free to use and will stay free.

---

## Windows installation

### 1. Download

1. Open the [releases page](https://github.com/specialaxe2/SPlowy/releases).
2. Open release **v0.3.0**.
3. Download `SPlowy_0.3.0.8_x64.msix` (19.5 MB) or the alternative installer
   `SPlowy_Setup_0.3.0_x64.exe` (15.2 MB).

The release notes and [RELEASES.md](RELEASES.md) list the exact sizes and
SHA-256 checksums.

The previous Windows releases `v0.2.0-windows` and
[v0.1.0](https://github.com/specialaxe2/SPlowy/releases/tag/v0.1.0) stay
available on their release pages.

### 2. Trust the signing certificate

Both Windows downloads are signed with the self-signed **SPlowy Development**
certificate (`CN=SPlowy Development`). The public certificate
`SPlowy-Development.cer` is attached to the release. Windows installs an MSIX
package only when that certificate is trusted in the machine's certificate
store. Do this once on the PC, as an administrator:

1. Put the public certificate file `SPlowy-Development.cer` on the PC.
2. In an administrator PowerShell window, run:
   ```
   Import-Certificate -FilePath SPlowy-Development.cer -CertStoreLocation Cert:\LocalMachine\TrustedPeople
   ```

### 3. Install

1. Double-click `SPlowy_0.3.0.8_x64.msix` and choose **Install**.
   Or, in PowerShell, run:
   ```
   Add-AppxPackage -Path SPlowy_0.3.0.8_x64.msix
   ```
2. Start **SPlowy** from the Start menu.

The package identity is `SPlowy.Desktop` and the package version is `0.3.0.8`.

**Alternative Windows installer:** double-click `SPlowy_Setup_0.3.0_x64.exe` and follow
the wizard. It installs per user by default, needs no administrator rights, and
writes to `%LOCALAPPDATA%\Programs\SPlowy`. Because it is signed with a
self-signed certificate, Windows SmartScreen may show an unknown-publisher
warning; choose **More info → Run anyway** if you downloaded the file from the
official release page and its checksum matches.

To check the checksum, open a Command Prompt and run:

```
certutil -hashfile SPlowy_0.3.0.8_x64.msix SHA256
```

### What the package does

* It installs SPlowy as a Windows app package with the identity
  `SPlowy.Desktop` and version `0.3.0.8`.
* It adds **SPlowy** to the Start menu and to **Settings → Apps → Installed apps**.
* It does not open a browser, install a service, add a startup entry, or change
  file associations.
* It does not copy your music. SPlowy writes to an audio file only when you use
  **Edit metadata** in a playlist and save.
* The Windows metadata editor works on MP3, FLAC, M4A/M4B and WAV files. OGG,
  Opus and AAC files show a clear message instead of saving.

### 3. First start

1. Open **SPlowy** from the Start menu. A window titled **SPlowy** opens.
2. Go to **Library → Sources**.
3. Select **Add source** and choose one of:
   * **Choose a music folder** — the standard Windows folder picker.
   * **Choose music files** — select one or more audio files.
   * **Enter a path** — type a folder or a single file path.
4. SPlowy scans the source. The source row shows progress and then a track
   count.
5. Select **Library → Songs** to see the result, or **Home** for a starting
   point.

The first scan of a large collection can take a while. Later scans are
incremental and skip files that have not changed.

### 4. Where SPlowy keeps its data on Windows

| Data | Location |
| --- | --- |
| Library database (tracks, playlists, albums, settings, history) | `Documents\slowy.sqlite` |
| Artwork cache | `Documents\SPlowy\artwork\` |
| Migration receipt, when the cache was adopted from an older build | `Documents\SPlowy\data-migration.json` |

Your music files are never copied into these folders. They stay where you put
them.

### 5. Updating SPlowy on Windows

There is no automatic update service.

1. Check the [releases page](https://github.com/specialaxe2/SPlowy/releases)
   when you want a newer version.
2. Install the newer `.msix`. It has the same identity (`SPlowy.Desktop`) and a
   higher version, so Windows replaces the old version in place.
3. Your library is not reset: the database and the artwork cache live outside
   the application package and are reused.

A newer version is optional. SPlowy does not check for updates on its own and
does not download anything in the background.

### 6. Uninstalling on Windows

1. Open **Settings → Apps → Installed apps**.
2. Find **SPlowy**, open its menu and choose **Uninstall**.

What is removed:

* The application package, its files and its Start-menu entry.

What stays:

* `Documents\slowy.sqlite` and `Documents\SPlowy\` — your library, playlists,
  settings and artwork.
* Every music file, untouched.

This is deliberate. Uninstalling must never destroy a library. If you want a
clean start later, delete `Documents\slowy.sqlite` and the `Documents\SPlowy`
folder by hand, with SPlowy closed.

### 7. If the Windows install fails

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md). Common causes:

* The Windows version is older than 2004.
* The download did not finish.
* The SPlowy Development certificate is not trusted in
  `LocalMachine\TrustedPeople` on this PC.
* A security policy blocks app packages on a managed PC.

Do not disable security software or change system policies to force an install.
Ask your administrator, or wait for a build that installs normally.

---

## Android installation

SPlowy for Android is distributed as an **APK file** directly from the official
releases page. It is not on Google Play.

### 1. Check that your device is supported

* Android **7.0 (API 24) or later**.
* One of these processor types:
  * **arm64-v8a** — almost every phone made since about 2017. Use
    `SPlowy_0.3.0_android-arm64-v8a.apk`.
  * **armeabi-v7a** — older 32-bit phones. Use
    `SPlowy_0.3.0_android-armeabi-v7a.apk`.
  * **x86_64** — mostly emulators. Use the
    `SPlowy_0.3.0_android-universal.apk` file.
* If you do not know which processor your device has, use
  `SPlowy_0.3.0_android-universal.apk`. It works on every supported device.

Do not use an Android version of SPlowy from any other site.

### 2. Download the APK

1. On your Android device, open
   <https://github.com/specialaxe2/SPlowy/releases/tag/v0.3.0>.
2. Under **Assets**, tap the APK you need (usually
   `SPlowy_0.3.0_android-arm64-v8a.apk`).
3. Wait until the download finishes. Do not install a partial file.

The release notes list the exact size and SHA-256 checksum of each APK. To check
the file on a Windows PC, connect the phone or copy the APK over, then run in a
Command Prompt:

```
certutil -hashfile SPlowy_0.3.0_android-arm64-v8a.apk SHA256
```

The value must match the SHA-256 in the release notes exactly.

### 3. Install the APK

Android does not allow apps from outside the Play Store to install other apps
until you allow it. This is a normal Android security step.

1. Open your **Downloads** notification, or open your file manager and find the
   downloaded APK.
2. Tap the APK. Android may show a message such as **"For your security, your
   phone is not allowed to install unknown apps from this source"**.
3. Tap **Settings** in that message. Turn on **Allow from this source** for the
   browser or file manager you used to open the file. The exact menu name
   differs by device: it is often **Settings → Apps → Special app access →
   Install unknown apps**.
4. Go back and tap the APK again, then tap **Install**.
5. When installation finishes, turn **Allow from this source** back off if you
   do not need it. It is safer to leave it off.

A few rules for staying safe:

* Allow installation **only** for the browser or file manager you used, and
  only after you checked that the file came from the official releases page and
  its checksum matched.
* Do not disable **Google Play Protect** or your phone's security warnings.
* If your phone or Play Protect says the app is unsafe, do not force the
  install. Delete the file and download it again from the official page. If the
  warning stays, report it in [Issues](../../issues).
* The APK is **self-signed** (it is not signed by Google Play or by a store
  identity), so some devices show a general "unknown source" warning. That
  warning is expected for an APK from outside the Play Store.

### 4. First launch

1. Tap **SPlowy** in your app list.
2. On first launch the app has no library yet. Open **Library → Sources**.
3. On Android 13 and later, Android may ask for permission to send
   notifications the first time you start playback. Allow it if you want the
   media notification and lock-screen controls. If you deny it, playback still
   works, but the notification is hidden. The app asks only once.
4. SPlowy asks for no storage permission at all. It only reads the folder or
   files you choose in the next step.

### 5. Import your music

1. Go to **Library → Sources** and select **Add source**.
2. Choose **Choose a music folder** to add a whole folder (subfolders are
   included), or **Choose music files** to add individual audio files.
3. Pick the folder or files in the Android system picker. On Android 11 and
   later, a folder is picked with **Use this folder** and **Allow**.
4. Android asks you to allow SPlowy to access the folder you picked. Allow it.
5. SPlowy scans the source. The source row shows progress and then a track
   count.

SPlowy keeps this permission across restarts and reboots. It does **not** copy
or move your files. If you later move or delete the folder, or remove its
permission, SPlowy marks the affected tracks as missing and keeps your
playlists. Add the folder again or move it back to restore them.

### 6. Play music and use playback controls

* Open **Library → Songs**, a playlist, an album or a source, then tap a song.
  The list you tapped from becomes the queue.
* The playback bar at the bottom shows the cover, title, artist, position and
  length.
* Use the play/pause button in the bar, or drag the progress bar to seek.
* Use the next and previous buttons, or swipe/tap the queue to manage it.
* Open **Settings → Audio** for gapless playback, crossfade (off, or 1–12
  seconds) and the 20-band equalizer.
* Playback continues when you leave the app or lock the screen. A media
  notification shows the current track and has previous, play/pause and next
  controls. Headphone and Bluetooth media buttons work while the app is
  running and the media session is active.
* Audio pauses when another app takes over sound (a call, a video, a voice
  assistant) and resumes when the interruption ends, unless the other app keeps
  the audio focus. A short notification sound ducks SPlowy's volume briefly
  instead of pausing it.
* On Android 13 and later, if you denied the notification permission, playback
  still works but there is no media notification. You can grant the permission
  later in Android settings: **Settings → Apps → SPlowy → Notifications**.

### 7. Where SPlowy keeps its data on Android

| Data | Location |
| --- | --- |
| Library database (tracks, playlists, albums, settings, history) | Inside the app's private storage |
| Artwork cache | Inside the app's private storage |

Your music files are never copied into the app. Android keeps them where they
are, and SPlowy reads them through the permission you gave to the folder or
files you picked.

### 8. Updating SPlowy on Android

There is no automatic update service.

1. Open the [releases page](https://github.com/specialaxe2/SPlowy/releases)
   when a newer Android version is announced.
2. Download and install the newer APK the same way as the first install.
3. If Android installs it over the old version, your library and settings stay.
4. If Android reports a signature conflict, uninstall the old version first.
   Uninstalling clears the app's library database and settings; your music
   files are not touched. Then install the new APK and add your music again.

SPlowy does not check for updates on its own.

### 9. Uninstalling on Android

1. Long-press **SPlowy** in your app list, or open **Settings → Apps → SPlowy**.
2. Choose **Uninstall** and confirm.

Uninstalling removes the app's library database, playlists, settings and
artwork cache. It does **not** remove your music files, and it does not remove
the folder permission from any other app.

---

## Development builds are not for public use

Development builds used while the app is being prepared — unpackaged Windows
builds started straight from the build folder, Android debug APKs or test
builds — are not published here, are not supported, and must not be
redistributed. They exist only to test the app on the development machine.

The Windows `.msix` package and `.exe` installer on the **v0.3.0** release are
the published Windows downloads. They are signed with the project's self-signed
SPlowy Development certificate; the steps above explain how to trust it.

The public downloads are the files attached to the releases on
<https://github.com/specialaxe2/SPlowy/releases>.
