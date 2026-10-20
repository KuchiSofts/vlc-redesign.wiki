# Installation

Two ways to get VLC Redesign, both from the **[latest release](https://github.com/KuchiSofts/vlc-redesign/releases/latest)**:

| | |
|---|---|
| **Installer** · `vlc-redesign-<version>-win64-setup.exe` | Recommended. Installs for you only (no administrator rights), adds it to the Start menu, can open your media files, and updates itself. |
| **Portable** · `vlc-redesign-<version>-win64.zip` | Unzip anywhere and run `vlc.exe`. Nothing is installed; delete the folder to remove it. |

**Requirements:** Windows 10 or 11, 64-bit. Both versions keep their settings, library and history in a `portable`
folder next to `vlc.exe`, so they never touch an official VLC installed on the same computer, and both can run
side by side with it.

## The installer

![The installer: Welcome, Options, the installation, Done](images/installer.png)

The installer is drawn like the app: the sidebar shows the steps, and the pages use the design's buttons and toggles.
It speaks English or Hebrew, following Windows.

### 1. Welcome

The design credit, with links to Juxtopposed's video, channel and Figma file, and the notice: VLC Redesign is an
unofficial build, not made or endorsed by VideoLAN. **Notice and licenses** shows the full notice; **Source code**
opens this repository.

### 2. Options

| Option | Default | What it does |
|---|---|---|
| **Install to** | your user's Programs folder | Where VLC Redesign goes. **Browse** picks another folder. On an update the folder can't change: the copy already installed is updated. |
| **Install for everyone** | (link) | Starts the installer again with administrator rights, for Program Files and every user of the computer. |
| **Open videos with VLC Redesign** | on | VLC Redesign becomes the player of video files (the 64 formats VLC plays: `.mp4`, `.mkv`, `.avi`, `.mov`, `.webm`, …). |
| **Open music with VLC Redesign** | on | The same for audio files (`.mp3`, `.flac`, `.m4a`, `.wav`, `.opus`, …, 51 formats). |
| **Open playlists with VLC Redesign** | on | The same for playlists (`.m3u`, `.m3u8`, `.pls`, `.xspf`, `.cue`, …, 14 formats). |
| **Play with VLC Redesign in right-click menus** | on | Adds **Play with VLC Redesign** and **Add to VLC Redesign queue** to the right-click menu of media files and folders. On Windows 11 they are under *Show more options*. |
| **Desktop shortcut** | on | A shortcut on the desktop. |

**How "Open with" works.** VLC Redesign always appears in *Open with* and in Windows' *Settings → Apps → Default apps*
for every format VLC plays. The three *Open … with VLC Redesign* options go further: they make it the default player of
those formats **wherever you haven't chosen another app yourself**. Windows protects the choices you made (for example
"Always use this app" in *Open with*), and no installer may change them; that's why the last page offers a button to
*Default apps*, where you can pick VLC Redesign for the rest. The previous default of every format is kept, and given
back when you uninstall.

### 3. Installing

A progress bar, the file being copied, and a tip. If VLC Redesign is open, the installer closes it first (politely,
so it saves its settings and position) and opens it again at the end, on what was playing.

### 4. Done

- **Make it your default player** (when you chose to open media files with it): **Open Default apps** opens the page of
  VLC Redesign in Windows' settings. On Windows 11, click **Set default** there to use it for all its formats; on
  Windows 10, choose it per format.
- **Open VLC Redesign now**: on by default.

## Installing for every user

The installer installs for your user only, which needs no administrator rights. To install for everyone, in Program
Files, click **Install for everyone** on the Options page (Windows asks for administrator rights), or start the
installer with `/ALLUSERS`. An update keeps the mode the program was installed with.

## Command line

The installer accepts the usual [Inno Setup parameters](https://jrsoftware.org/ishelp/index.php?topic=setupcmdline),
for example:

| Parameter | |
|---|---|
| `/SILENT`, `/VERYSILENT` | No questions: the choices of the last install are kept, or the defaults on a first install |
| `/DIR="D:\Apps\VLC Redesign"` | Another install folder |
| `/ALLUSERS`, `/CURRENTUSER` | For everyone (Program Files), or for you only |
| `/LANG=en`, `/LANG=he` | The language of the installer |
| `/LOG="C:\path\setup.log"` | Writes a log of the installation |

## Uninstalling

**Settings → Apps → Installed apps → VLC Redesign → Uninstall**. The uninstaller closes VLC Redesign if it is open,
removes the program, its shortcuts, *Open with* and right-click entries, and gives every file type back to the app it
had before. It then asks whether to **also delete your settings, library and history** (the `portable` folder); the
answer *No* keeps them for a later install.

## The portable version

Unzip `vlc-redesign-<version>-win64.zip` anywhere (a USB drive works) and run `vlc.exe`. The empty `portable` folder in
the zip keeps your settings, library and history next to the program. It doesn't register file types; to open files
with it, use *Open with → Choose another app → Browse* to `vlc.exe`. Updates: download the new zip and copy your
`portable` folder into it (see [Updates](Updates)).

## SmartScreen

The releases are not code-signed, so Windows SmartScreen may warn about an unknown publisher the first time. Click
**More info → Run anyway**, or [build it yourself](Building-from-Source). Every release lists the SHA-256 of its files
in `SHA256SUMS.txt`.
