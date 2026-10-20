# Troubleshooting and FAQ

## Windows warns about an unknown publisher

The releases are not code-signed, so SmartScreen warns the first time: **More info → Run anyway**. Check the file against
`SHA256SUMS.txt` of the release if you like (`Get-FileHash .\vlc-redesign-*-setup.exe` in PowerShell), or
[build it yourself](Building-from-Source).

## Does it replace my official VLC?

No. VLC Redesign installs in its own folder, keeps its settings, library and history in its own `portable` folder, and
uses its own file type entries. Both can be installed and run at the same time. The only thing they can share is the
default app of a file type, which you choose.

## My videos still open with another app

Windows keeps the default apps you chose yourself, and no installer may change them. Open **Settings → Apps → Default
apps → VLC Redesign** and click **Set default** (Windows 11), or choose it per format (Windows 10); or right-click a
file → **Open with → Choose another app → VLC Redesign → Always**. The installer's last page has a button to that page.

## The first start after installing is slow

That's usually your antivirus scanning the ~600 files of a new program. The next starts take well under a second.

## How do I leave fullscreen?

<kbd>Esc</kbd>, or <kbd>F</kbd> again, or <kbd>F11</kbd>, or double-click the video. This works from the player and
from the library.

## Where are my settings?

In the `portable` folder next to `vlc.exe` (for the installer: your user's *Programs\VLC Redesign\portable*):

| File | |
|---|---|
| `vlc\vlcrc` | VLC's options |
| `vlc\vlc-qt-interface.ini` | The interface: theme, accent colour, window, control bar profiles |
| `ml\` | The media library: your media, resume points, playlists, thumbnails |

**Settings → General → Advanced Options → Open configurations folder** opens it. **Reset all settings** (same place)
puts every option back to its default.

## Something is wrong: how do I report it?

Open an [issue](https://github.com/KuchiSofts/vlc-redesign/issues/new/choose): what you did, what happened, your
Windows version and the version of VLC Redesign (**⋯ → About VLC**). A log helps: **Settings → General → Save a log**,
restart, reproduce the problem, and attach the `vlc-log.txt` it writes (look through it first: it lists the files you
played).

Please report problems of VLC Redesign here, not to VideoLAN.

## Is it safe? Is it legal?

VLC Redesign is free software under the GNU GPL, like VLC; the full source is in this repository, and every release is
built from a tagged commit. The design is used under its CC BY 4.0 license, with credit to Juxtopposed. VLC is a
trademark of VideoLAN, and this unofficial build says so everywhere. See [Credits and license](Credits-and-License).

## Why VLC 4 and not VLC 3?

The redesign needs VLC 4's new Qt Quick interface. VLC 4 is still in development: expect the occasional rough edge,
and report it.

## Known limitations

- Windows only for now (64-bit, Windows 10 and 11).
- English interface only (the installer also speaks Hebrew).
- Media Information, Bookmarks, Convert/Stream, Open Disc, Capture and Messages still use VLC's classic windows.
- The waveform seek bar works for local files up to 1 GB and 8 minutes.
- HDR output needs the libplacebo video output.
