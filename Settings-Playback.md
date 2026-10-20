# Settings: Playback

**⋯ → Settings → Playback** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). Resuming, playback speed, repeat and shuffle, what happens at the end, seeking and discs.

![Settings: Playback](images/settings-playback.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### Startup
- **Continue where you left off**: dropdown: Never / Ask / Always. Default: Ask. Whether playback resumes where it was left off. <sub>VLC option: `restore-playback-pos`</sub>
- **Start playing as soon as a file opens**: toggle. Default: on. Starts playing the play queue as soon as it is loaded. <sub>VLC option: `playlist-autostart`</sub>
- **Default playback speed**: slider from 0.25× to 2× in 0.25 steps. Default: 1.0×. *Applies after a restart.* The playback speed VLC starts with (1.0 = normal). <sub>VLC option: `rate`</sub>
- **Pause when another app uses audio**: toggle. Default: on. Pauses playback automatically when audio communication, such as a call, is detected. <sub>VLC option: `playlist-cork`</sub>

### Tracks
- **Preferred video quality**: dropdown: Best available / Full HD (1080p) / HD (720p) / Standard (576p) / Low (360p) / Very low (240p). Default: Best available. When several versions of a stream exist, VLC picks the one closest to this height without going over. Useful with limited CPU or bandwidth. <sub>VLC option: `preferred-resolution`</sub>
- **Preferred menu language**: dropdown: Auto, then Arabic, Chinese, Czech, Danish, Dutch, English, Finnish, French, German, Greek, Hebrew, Hindi, Hungarian, Indonesian, Italian, Japanese, Korean, Malay, Norwegian, Persian, Polish, Portuguese, Romanian, Russian, Spanish, Swedish, Thai, Turkish, Ukrainian, Vietnamese (plus any custom value already set). Default: Auto. Language of DVD and Blu-ray menus. <sub>VLC option: `menu-language`</sub>
- **Default audio track**: number field counted from 1. Empty (placeholder "1") lets VLC choose. Default: VLC chooses (-1). Which audio track number to play by default. <sub>VLC option: `audio-track` (stored from 0)</sub>
- **Default subtitle track**: number field counted from 1. Empty lets VLC choose. Default: VLC chooses (-1). Which subtitle track number to show by default. <sub>VLC option: `sub-track`</sub>

### Order
- **Repeat**: dropdown: Off / One / All. Default: Off. Repeats the current item (One) or the whole play queue (All). It also applies to the current play queue when the window closes. <sub>VLC option: `repeat` (One) and `loop` (All)</sub>
- **Shuffle**: toggle. Default: off. Plays the play queue in random order until stopped. <sub>VLC option: `random`</sub>
- **Stop after each item**: toggle. Default: off. Stops playback after each item of the play queue. <sub>VLC option: `play-and-stop`</sub>
- **When playback finishes**: dropdown: Stop / Quit VLC. Default: Stop. Whether VLC stops or quits at the end of the play queue. <sub>VLC option: `play-and-exit`</sub>

### Seeking
- **Seek precisely**: toggle. Default: on. Inverse of `input-fast-seek`. Seeks to the exact time asked for. This is slower than seeking to the nearest key frame.
- **Show thumbnail while scrubbing**: toggle. Default: on. Shows the frame at the hovered position above the seek bar. <sub>VLC option: `qt-seek-thumbnail`</sub>

### Files & Discs
- **Default optical drive**: dropdown of the computer's CD/DVD drives (`-` when there is none). Default: empty on Windows. The default DVD drive (or file) to use, e.g. `D:`. <sub>VLC option: `dvd`</sub>
- **Repair damaged AVI files**: dropdown: Ask / Always / Never / When needed. Default: Ask. Rebuilds the index of damaged or incomplete (unseekable) AVI files. <sub>VLC option: `avi-index`</sub>
- **Load matching .mkv files from the same folder**: toggle. Default: on. Preloads the Matroska files in the same folder to find linked segments. Not good for broken files. <sub>VLC option: `mkv-preload-local-dir`</sub>

### Advanced Options
- **Start paused**: toggle. Default: off. Pauses each item of the play queue on its first frame. *(Developer mode only.)* <sub>VLC option: `start-paused`</sub>
- **Pause on the last frame of each item**: toggle. Default: off. Pauses each item on its last frame. *(Developer mode only.)* <sub>VLC option: `play-and-pause`</sub>
- **Resume the last playback states (tracks, speed...)**: toggle. Default: off. Resumes the last playback state, such as the selected tracks, speed and aspect ratio. *(Developer mode only.)* <sub>VLC option: `restore-playback-states`</sub>
- **Time-shift buffer folder**: folder field with a **Browse** button ("Choose a time-shift buffer folder"). Default: empty (VLC's temporary folder). Folder for the temporary files used to pause and rewind live streams. <sub>VLC option: `input-timeshift-path`</sub>
- **Time-shift buffer size**: dropdown: Small (10 MiB) / Medium (VLC's default, 50 MiB) / Large (200 MiB), plus any custom size already set. Default: Medium. Maximum size of the temporary time-shift files. <sub>VLC option: `input-timeshift-granularity`</sub>

---

← [Controls](Settings-Controls) · [All settings](Settings) · [Video](Settings-Video) →
