# Building from source

VLC Redesign is built for Windows by cross-compiling in Docker, with VLC's own build scripts.

## What you need

- Windows 10 or 11 with **Docker Desktop** (Linux containers)
- **Git**, and **PowerShell**
- For the installer: **Inno Setup 6.7** or later (`winget install JRSoftware.InnoSetup`, or `choco install innosetup`)
- Tens of GB of disk for the build volume, and time: the first build takes a while (it fetches VLC's prebuilt
  dependencies); the next ones only rebuild what changed

## Build

```powershell
git clone https://github.com/KuchiSofts/vlc-redesign.git
cd vlc-redesign
# A portable debug build in %USERPROFILE%\source\vlc-win64
.\extras\juxtopposed\win64-docker.ps1
# Only what changed since the last build
.\extras\juxtopposed\win64-docker.ps1 -Quick
```

Run the result with `vlc.exe` of the output folder.

## A release

```powershell
.\extras\juxtopposed\make-release.ps1          # full release build
.\extras\juxtopposed\make-release.ps1 -Quick   # only what changed
```

It reads the version from `modules/gui/qt/util/redesign_version.hpp`, builds in release mode, then writes to
`%USERPROFILE%\source\vlc-redesign-dist`:

| File | |
|---|---|
| `vlc-redesign-<version>-win64-setup.exe` | The installer (`extras/juxtopposed/installer/vlc-redesign.iss`) |
| `vlc-redesign-<version>-win64.zip` | The portable version, with a fresh plugin cache |
| `SHA256SUMS.txt` | The checksums the updater checks |

The installer's look is drawn by `extras/juxtopposed/installer/make-art.py` (Pillow and fontTools): run it after changing
the pieces of the wizard.

## Where things are

| | |
|---|---|
| `modules/gui/qt/` | The interface (Qt 6, QML): the redesign lives here |
| `modules/gui/qt/util/redesign_updater.*` | The updater |
| `modules/gui/qt/util/thumbnail_image_provider.*` | Frame previews and thumbnails |
| `extras/juxtopposed/` | The Windows build, the release script, the installer |
| `.github/workflows/` | The Windows build of every pull request, and the weekly merge of VLC |

## Staying close to VLC

Every week a GitHub Action merges the new commits of VLC into a pull request, and every pull request is built for
Windows. The changes outside the interface are listed in the
[changelog](https://github.com/KuchiSofts/vlc-redesign/blob/main/CHANGELOG.md#differences-from-upstream-vlc).

## Contributing

Pull requests are welcome: keep them focused, describe what you changed and how you tested it, and keep the design
faithful to Juxtopposed's Figma file. Ideas go to [suggestions](https://github.com/KuchiSofts/vlc-redesign/issues/new?template=feature_request.yml),
and the [roadmap](https://github.com/KuchiSofts/vlc-redesign/blob/main/ROADMAP.md) shows what's next.
