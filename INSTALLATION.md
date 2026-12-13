# Installing, updating and removing SPlowy

**SPlowy is currently available exclusively for Windows PC.**

> **The first public release is in final preparation and is not published yet.**
>
> **SPlowy is currently available only for Windows PC.** The download is a single
> Windows installer, `SPlowy_Setup_0.1.0_x64.exe`. It will appear on the
> [releases page](https://github.com/specialaxe2/SPlowy-Downloads/releases) when
> the release is published. Until then that page shows no download, and this
> repository does not contain an installer.

## 1. Before you install

Check [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md). You need:

* Windows 10 version 2004 (build 19041) or later, or Windows 11.
* A 64-bit (x64) PC.
* Your music files somewhere on a local disk, an external drive or a network
  share.

You do not need an account, a subscription or an internet connection. SPlowy is
free to use and will stay free.

## 2. Where to get SPlowy

The only official download location is:

**<https://github.com/specialaxe2/SPlowy-Downloads/releases>**

Do not download SPlowy from a file-sharing site, a mirror or a search advert. A
build from an unknown source can be changed by someone else.

## 3. How the Windows install works

SPlowy is a Windows program file and a wizard. The steps are:

1. Open the releases page and read the notes for version 0.1.0 (build 6).
2. Download `SPlowy_Setup_0.1.0_x64.exe` (about 16 MB).
3. Run the file. Windows asks nothing about an administrator password: the
   default install is for your own user account.
4. Choose **Install**. The wizard copies about 43 MB.
5. Start **SPlowy** from the Start menu.

The installer is **not code-signed yet**. Windows SmartScreen can therefore show
"Windows protected your PC" with **Unknown publisher**. To continue, choose
**More info**, then **Run anyway**. The SHA-256 checksum in the release notes is
how you check that the file is the one published there:

```
certutil -hashfile SPlowy_Setup_0.1.0_x64.exe SHA256
```

If your browser asks before it keeps an `.exe`, confirm the download and then
check the checksum.

### What the installer does

* It installs SPlowy into `%LOCALAPPDATA%\Programs\SPlowy` by default. You can
  choose another folder, or ask for an all-users install that needs an
  administrator.
* It adds **SPlowy** to the Start menu and to **Settings → Apps → Installed apps**.
* It offers a desktop shortcut as an option. It is off by default.
* It registers its own uninstaller.
* It does not open a browser, install a service, add a startup entry, or change
  file associations.
* It does not copy your music and never writes to your library files.

## 4. First start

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

A shorter version of these steps is in [FIRST_STEPS.md](FIRST_STEPS.md).

## 5. Where SPlowy keeps its data

| Data | Location |
| --- | --- |
| Library database (tracks, playlists, albums, settings, history) | `Documents\slowy.sqlite` |
| Artwork cache | `Documents\SPlowy\artwork\` |
| Migration receipt, when the cache was adopted from an older build | `Documents\SPlowy\data-migration.json` |

Your music files are never copied into these folders. They stay where you put
them.

## 6. Updating SPlowy

There is no automatic update service.

1. Check the [releases page](https://github.com/specialaxe2/SPlowy-Downloads/releases)
   when you want a newer version.
2. Run the newer installer. It replaces the old version in place.
3. Your library is not reset: the database and the artwork cache live outside
   the application package and are reused.

A newer version is optional. SPlowy does not check for updates on its own and
does not download anything in the background.

There is **no promised update schedule**. Release notes state what changed; they
do not promise a date for the next version.

## 7. Uninstalling

1. Open **Settings → Apps → Installed apps**.
2. Find **SPlowy**, open its menu and choose **Uninstall**.

What is removed:

* The application and its Start-menu entry.

What stays:

* `Documents\slowy.sqlite` and `Documents\SPlowy\` — your library, playlists,
  settings and artwork.
* Every music file, untouched.

This is deliberate. Uninstalling must never destroy a library. If you want a
clean start later, delete `Documents\slowy.sqlite` and the `Documents\SPlowy`
folder by hand, with SPlowy closed.

To reinstall, install the package again. SPlowy finds the same library.

## 8. If the install fails

See [TROUBLESHOOTING.md](TROUBLESHOOTING.md). Common causes:

* The Windows version is older than 2004.
* The download did not finish.
* A security policy blocks installers on a managed PC.
* SmartScreen showed an unknown publisher warning and you chose not to continue.

Do not disable security software or change system policies to force an install.
Ask your administrator, or wait for a build that installs normally.

## 9. Development builds are not for public use

Development builds used while the app is being prepared are Windows app packages
(`.msix`) signed with a project development certificate, or unpackaged builds
started straight from the build folder. Those builds are not published here, are
not supported, and must not be redistributed. They exist only to test the app on
the development machine.

The public installer is a separate, ordinary Windows `.exe` installer. It is
**not** signed with the development certificate and has no code signature yet.
