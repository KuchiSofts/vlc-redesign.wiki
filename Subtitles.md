# Subtitles

## The tracks menu

![The tracks menu: subtitles](images/subtitles-menu.png)

The **Subtitles** button of the control bar opens the tracks menu, with three tabs:

| Tab | |
|---|---|
| **Subtitles** | The subtitle tracks of the media (*Embedded Tracks*, or *None*), subtitle files added to it (*External Tracks*), the timing, and the series preset |
| **Audio** | The audio tracks, the output device (with a refresh button), and the audio delay |
| **Video** | The video tracks, the playback speed, the chapters and the bookmarks |

At the bottom, **Playback** and **Show Preferences** open the matching pages of [Settings](Settings).
<kbd>V</kbd> cycles the subtitle tracks and <kbd>B</kbd> the audio tracks ([shortcuts](Keyboard-Shortcuts)).

## Your choice is remembered

The subtitle (and audio) track you pick stays with the file: play it again and it comes back the same, even when you open
it straight from Windows. For a series, the **series preset** does the same for every episode.

## Timing

Subtitles too early or too late?

- **The slider** in *Subtitle timing* moves them, in milliseconds (+ = later).
- **By ear**: when you hear a line, click **Mark voice heard**; when its text shows, click **Mark text seen**: the delay
  between the two is applied. **Reset** goes back to 0. The keys: <kbd>Shift</kbd>+<kbd>H</kbd>, <kbd>Shift</kbd>+<kbd>J</kbd>,
  <kbd>Shift</kbd>+<kbd>K</kbd>.
- **Step by step**: <kbd>G</kbd> (earlier) and <kbd>H</kbd> (later).

### Series preset

Under the timing, **Series preset → Save** keeps the tracks and the timing you chose for the episodes of the same series
(the folder of the file: "Applies to episodes of …"). Every episode then opens with them. **Remove** forgets the preset.
It needs a local file.

## Adding subtitles

The **+** of *External Tracks* opens **Add Subtitles**:

| Source | |
|---|---|
| **From Computer** | A subtitle file, or a folder of them |
| **From Link** | A direct HTTPS link to a subtitle file |
| **From OpenSubtitles** | Search [OpenSubtitles](https://www.opensubtitles.com) by title or episode and language, and download the file you pick. It needs your own OpenSubtitles API key (and account); your credentials are used for this session only, and downloads count against your OpenSubtitles quota. |

And where it applies: **To This File**, **To This Folder** (every video of the folder), or **To This Playlist**. The
choice is kept in the media library, so the subtitles come back next time.

Files next to the video load by themselves, when their name matches the video's (`Movie.mkv` and `Movie.srt`,
`Movie.en.srt`…), and so do those in a `subtitles` or `subs` folder next to it. **Settings → Subtitles** sets how close
the name must be.

## How they look

**Settings → Subtitles → Appearance** ([details](Settings-Subtitles)): font, size (by name or in pixels), bold, colour and
opacity, outline, shadow, a background box, and the height above the bottom. <kbd>Ctrl</kbd>+mouse wheel changes the size
while you watch, <kbd>Ctrl</kbd>+<kbd>0</kbd> resets it.

## Languages and encoding

**Settings → Subtitles → Tracks & Languages**: the language VLC picks by default, and the character encoding of text
subtitle files (*Automatic* works for most; choose one when accents or non-Latin letters look wrong). Right-to-left
languages like Hebrew and Arabic are laid out right to left.
