# SPlowy — release information

**SPlowy is currently available exclusively for Windows PC.**

## Current status

**SPlowy is currently available only for Windows PC. Version 0.1.0 (build 6) is
in final preparation and is not published yet.**

* There is **no public release** yet. The 0.1.0 release exists as a draft and is
  not visible to the public until it is published.
* The download will be **`SPlowy_Setup_0.1.0_x64.exe`** — 16,655,277 bytes, x64,
  built with Inno Setup, **unsigned**.
* SHA-256:
  `3C98DC01BB2375BFE6FF92E43EA72F60A5A52F7EC71A42465E0EB3E2FC15D2B6`
* The download page is
  <https://github.com/specialaxe2/SPlowy-Downloads/releases>. It shows the file
  when the release is published.
* This repository contains documentation and support material only. It does not
  contain a build.

An unverified development build will not be uploaded. A public download appears
only when the build is suitable for other people to install.

## Version numbering

SPlowy uses `major.minor.patch+build`. The version in the app's **Settings →
About** is shown as `0.1.0 (build 6)`, which corresponds to `0.1.0+6` in the
build configuration.

The installer carries a four-part file version derived from the same numbers
(`0.1.0+6` → `0.1.0.6`). The installed program appears in **Settings → Apps** as
**SPlowy 0.1.0**. A newer installer replaces an older one in place.

## Development build

| Item | Value |
| --- | --- |
| Version | 0.1.0 (build 6) |
| Stage | Development build, not published |
| Platform | Windows PC x64 |
| Distribution | None. Internal testing only. |
| Public installer | `SPlowy_Setup_0.1.0_x64.exe`, unsigned, prepared for release |

The development build is signed with a project development certificate for local
testing. That certificate is not a public code-signing identity. Anything signed
with it is unsuitable for public distribution and must not be shared as an
official download.

Do not redistribute this build, and do not treat it as a preview release.

## What a public release will include

When the first public build is published, its release notes will state:

* the version number and build;
* the Windows versions it was tested on;
* the known limitations of that build;
* how to install, update and uninstall it;
* the checksum or signature information needed to verify the download.

## No schedule

There is **no release schedule** and no promised cadence. This project does not
promise regular updates, monthly builds, or a date for the next version. Release
notes describe what changed in a build that exists; they do not forecast.

## Platforms

| Platform | Status |
| --- | --- |
| Windows PC (x64) | The only platform SPlowy exists on |
| Android | Not available, not announced, no release date |
| iOS | Not available, not announced, no release date |
| macOS | Not available, not announced, no release date |
| Linux | Not available, not announced, no release date |

## Release history

No public release has been made. This section will list public versions only,
with their real dates. It is empty on purpose.

## Related documents

* [INSTALLATION.md](INSTALLATION.md)
* [SYSTEM_REQUIREMENTS.md](SYSTEM_REQUIREMENTS.md)
* [CHANGELOG policy: release notes are published with each public build]
