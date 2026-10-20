# Updates

VLC Redesign checks this repository's [releases](https://github.com/KuchiSofts/vlc-redesign/releases) for a new
version.

## When it checks

- **Automatically**, at most once a day, a few seconds after VLC Redesign starts. Turn it off with
  **Settings → General → Check for updates automatically** ([details](Settings-General)).
- **On request**: **⋯ → About VLC → Check for updates**.

![About, with the update status and the design credit](images/about.png)

## When a new version is out

A card appears in the corner of the window, with the version and what's new:

| Button | |
|---|---|
| **Update now** (installed copy) | Downloads the installer, checks it against the release's `SHA256SUMS.txt`, closes VLC Redesign, installs the update, and opens VLC Redesign again on what was playing, where it was. Nothing to click in between. |
| **Download** (portable copy) | Opens the [latest release](https://github.com/KuchiSofts/vlc-redesign/releases/latest) page. |
| **What's new** | The release notes on GitHub. |
| **Skip** | No card for this version again (a manual check still shows it). |
| **×** | Hides the card until the next start. |

When you check from About, the result shows in About itself (up to date, a new version, or why the check failed),
and the card stays out of the way.

## Updating the portable version

1. Download `vlc-redesign-<version>-win64.zip` and unzip it.
2. Copy the `portable` folder of your current copy into the new one (replace the empty one).
3. Run the new `vlc.exe`, then delete the old folder.

## Updating by hand

Running a newer installer over an installed copy updates it too: it keeps the install folder, your settings and your
choices, closes VLC Redesign politely if it is open, and opens it again afterwards.

## What an update keeps

Everything that is yours: settings, library, history, resume points, playlists, control bar profiles, and the
installer's choices (file types, right-click menu, desktop shortcut).
