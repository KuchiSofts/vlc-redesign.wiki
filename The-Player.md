# The player

![The player](images/player.png)

The video sits in a frame with rounded corners, the title bar on top, the control bar at the bottom. The bars hide in
fullscreen and come back when you move the mouse ([Settings → Interface](Settings-Interface) sets when they hide).

## The title bar

| | |
|---|---|
| **Cone** | VLC Redesign |
| **⋯** | The main menu: open files, folders, network streams, discs and capture devices; convert; recent media; control bar profiles; keyboard shortcuts; Customize Player; Settings; About |
| **Sidebar** | The library next to the video ([see below](#the-library-next-to-the-video)) |
| **Folder** (e.g. *Videos*) | The folder of what plays, opened next to the video |
| **Title** | What plays |
| **Minimize, maximize, close** | The window's buttons |

![The main menu](images/main-menu.png)

## The control bar

The default layout (change it with [Customize the player](Customize-the-Player)):

| | |
|---|---|
| **Previous**, **Play / Pause**, **Next** | The play button shows the accent colour while paused |
| **Time**, **seek bar**, **length** | Click the length to show the time left instead, and again to go back |
| **Volume** | The cone-shaped slider, up to 200 % ([Settings → Audio](Settings-Audio) sets the maximum) |
| **Audio** | The effects: equalizer, compressor, spatializer, stereo widener; video effects in the next tab ([Audio and video](Audio-and-Video)) |
| **Subtitles** | Video, audio and subtitle tracks, and the subtitle timing ([Subtitles](Subtitles)) |
| **Settings** (gear) | The player menu: profile, Customize player, Hide player UI, Sleep timer, Preferences |
| **Queue** | The queue card ([Queue and playlists](Queue-and-Playlists)) |
| **Fullscreen** | At the right end, away from the window's *Close* |

## Frame previews on the seek bar

Hover the seek bar of a video: a frame of that moment appears above it, with its time. The frames around the pointer are
decoded ahead while you hover, and kept, so sweeping along the bar (or back) shows them at once.

- For local, seekable videos. Turn it off with **Settings → Playback → Show thumbnail while scrubbing**.
- The frame is the nearest key frame (the preview seeks fast); the time is the exact one under the pointer.
- For music, the seek bar becomes a **waveform** of the song (local files up to 1 GB and 8 minutes).

## Continue where you left off

![The resume card](images/player-resume.png)

Opening a media you stopped in the middle shows a small card: **Continue** goes back to where you were, **Dismiss** starts
from the beginning. **Settings → Playback → Continue where you left off** chooses *Ask*, *Always* or *Never*.

## Sleep timer

![The sleep timer](images/sleep-timer.png)

**Settings (gear) → Sleep timer**: after a number of minutes, **Stop playback** or **Pause playback**. **Start timer**
starts it; the same place shows the time left and cancels it. It keeps running across the next tracks.

## Fullscreen

<kbd>F</kbd>, <kbd>F11</kbd>, a double-click on the video, or the fullscreen button. <kbd>Esc</kbd> (or <kbd>F</kbd>
again) leaves it, from the player or from the library. In fullscreen the video fills the screen without its frame.

## Picture-in-picture, mini player

- **Picture in Picture** (a button you can add to the bar): the video in a small window that stays on top of the others.
- In the library, a **mini player** in the corner shows what plays, with its queue.

![The library with the mini player](images/mini-player.png)

## The library next to the video

The sidebar button of the title bar opens a compact library over the left of the player: Home (recent media), Videos,
Music, Network, Playlists, Recent, and the folders. A click opens a folder, a double click plays a media. The arrow at
its top opens the full library.

![The library next to the video](images/compact-library.png)

## Other controls

Buttons you can add to the bar ([the full list](Customize-the-Player#the-buttons)): **playback speed**, **±10 s** and
**±15 s** jumps, **A-B loop** (repeats the part between two points), **stop**, **repeat**, **shuffle**, **record**,
**snapshot**, **zoom**, **HDR**, **bookmarks**, **chapters**, **favourite**, and text about what plays.

The mouse: a click on the video plays or pauses, a double click toggles fullscreen, the wheel changes the volume
([Settings → Controls](Settings-Controls) changes all three).
