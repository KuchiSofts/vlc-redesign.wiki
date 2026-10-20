# Customize the player

The control bar at the bottom of the player is edited right on the player: drag buttons into it, out of it, or along it,
and keep your layouts as **profiles**.

![Customizing the player: profiles, dragging a button out and two in, saving](images/customize.gif)

▶ [The same in full quality (MP4)](https://github.com/KuchiSofts/vlc-redesign/blob/main/docs/media/customize.mp4)

## Open the editor

**⋯ → Customize Player**. From the library, the player opens first (and closes again when you're done, if nothing
plays). The editor is a panel over the player; the control bar underneath shows a dashed box around each of its
buttons: that's the bar you are editing.

![The editor: profiles at the top, the buttons below, the bar of the player underneath](images/customize-editor.png)

## Add, move, remove

| To | Do |
|---|---|
| **Add** a button | Drag it from the grid onto the bar. An orange line shows where it goes: before or after the button under the pointer, or between two buttons. |
| **Move** a button | Drag it along the bar, or to another part of the bar (the bar has a left, a middle and a right part). |
| **Remove** a button | Drag it from the bar into the grid ("Drop here to remove from the player"). |
| **Keep** the changes | **Save**. |
| **Drop** the changes | **Cancel** or <kbd>Esc</kbd>: the bar goes back to how it was. |

## Profiles

A profile is a whole layout of the bar, with its own settings. Pick one at the top of the editor, or any time with
**⋯ → Profile**.

| Built in | |
|---|---|
| **Default** | The layout of the design: previous, play, next; the time and seek bar; volume, audio, subtitles, settings, queue, fullscreen |
| **Movies**, **Shows**, **Music**, **Work** | Layouts for each use, from the design |

- **New**: a profile with the default layout, named by you.
- **Rename**: renames the profile shown.
- **Clone**: a copy of the profile shown, to change without losing the original.
- **Delete**: deletes the profile shown (asks first).

New, Rename and Clone ask for a name in the design's dialog; the profile is kept by **Save**, dropped by **Cancel**.

## The buttons

The grid offers every button the bar can hold:

| Button | What it does |
|---|---|
| **Spacer** | Empty space between buttons |
| **Divider** | A thin line between groups of buttons |
| **Playback Speed** | Shows the speed (1x) and opens the speed menu |
| **Forward 10s**, **Backward 10s** | Jumps 10 seconds |
| **Forward 15s**, **Backward 15s** | Jumps 15 seconds (the lengths can be changed: [Settings → Controls](Settings-Controls)) |
| **Stop** | Stops playback |
| **Repeat** | Off / all / one |
| **Shuffle** | Plays the queue in random order |
| **Record** | Records what plays (shown in the accent colour while recording) |
| **Snapshot** | Saves the current frame as an image ([Settings → Video](Settings-Video) sets where) |
| **Picture in Picture** | Plays the video in a small window that stays on top |
| **HDR** | HDR output: Auto, Off, HDR10, HLG (needs the libplacebo video output) |
| **Zoom** | Zooms into the picture |
| **Right Sidebar** | Shows or hides the queue card |
| **Quit VLC** | Closes VLC Redesign |
| **VLC Settings** | Opens [Settings](Settings) |
| **Go Home** | Back to the library's Home |
| **Thumbnail** | The artwork or a frame of what plays |
| **File Name**, **Artist Name**, **Folder Name**, **Playlist Name** | Text about what plays |
| **Properties** | Media information |
| **Replay** | Starts the media again |
| **Chapters** | The chapters of the media |
| **Favorite** | Adds what plays to your favourites |
| **Bookmark** | Adds a bookmark at the current time |
| **Bookmarks** | The bookmarks of the media |
| **Playlists** | Your playlists |

## The fullscreen button

It sits at the right end of the bar, away from the window's *Close* button. Move it or take it out like any other:
<kbd>F</kbd>, <kbd>F11</kbd> and a double-click on the video still toggle fullscreen, and <kbd>Esc</kbd> leaves it.
