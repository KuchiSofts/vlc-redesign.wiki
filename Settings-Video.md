# Settings: Video

**⋯ → Settings → Video** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). The video output, the picture (deinterlacing, aspect ratio, cropping, zoom) and snapshots.

![Settings: Video](images/settings-video.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### Output
- **Enable video**: toggle. Default: on. Turns video output off completely, so video is not even decoded. This saves processing power. <sub>VLC option: `video`</sub>
- **Start videos in fullscreen**: toggle. Default: off. Starts videos in fullscreen mode. <sub>VLC option: `fullscreen`</sub>
- **Stop the screensaver during playback**: toggle. Off = Never, on = Always. Default: on (Always). VLC also supports "When fullscreen" (2), which shows here as on. Disables the screensaver during video playback. <sub>VLC option: `disable-screensaver`</sub>
- **Play video as desktop wallpaper**: toggle. Default: off. Shows the video as the desktop background. <sub>VLC option: `video-wallpaper`</sub>

### Picture
*(Only while a video is playing. Otherwise the page shows "Play video to adjust and preview the picture.")*
- **Hue**: slider from −180 to +180. Default: 0. Filter `adjust` (`hue`).
- **Brightness**: slider from 0 to 2. Default: 1. Filter `adjust` (`brightness`).
- **Contrast**: slider from 0 to 2. Default: 1. Filter `adjust` (`contrast`).
- **Saturation**: slider from 0 to 3. Default: 1. Filter `adjust` (`saturation`).
- **Gamma**: slider from 0.01 to 10. Default: 1. Filter `adjust` (`gamma`).
- **Reset picture**: button **Reset**. Puts the five sliders back to their defaults and turns the image-adjust filter off.

Moving any slider turns on VLC's image-adjust video filter and previews the change live. The values are saved with the other settings when the window closes.

### Deinterlacing
- **Deinterlacing**: dropdown: Automatic / Off / On. Default: Automatic. Whether interlaced video is deinterlaced. <sub>VLC option: `deinterlace`</sub>
- **Method**: dropdown: Automatic, Discard, Blend, Mean, Bob, Linear, X, Yadif, Yadif (2x), Phosphor, Film NTSC (IVTC). Default: Automatic. The deinterlacing method used for video processing. <sub>VLC option: `deinterlace-mode`</sub>

### Framing
- **Aspect ratio**: dropdown: Automatic, 16:9, 4:3, 1:1, 16:10, 2.21:1, 2.35:1, 2.39:1, 5:4 (plus any custom value already set). Default: Automatic. Forces the source aspect ratio, for example for DVDs that claim 16:9 but are really 4:3. <sub>VLC option: `aspect-ratio`</sub>
- **Crop**: dropdown: None, 16:9, 4:3, 1:1, 16:10, 2.21:1, 2.35:1, 2.39:1, 5:4. Default: None. Crops the source video to this aspect. <sub>VLC option: `crop`</sub>
- **Scale video to the window**: toggle. Default: on. Lets the video scale to fit the window or the fullscreen. <sub>VLC option: `autoscale`</sub>
- **Zoom**: dropdown: 1:4 Quarter / 1:2 Half / 1:1 Original / 2:1 Double. Default: 1:1 Original. Zooms the video by this factor. <sub>VLC option: `zoom`</sub>
- **Position in the window**: dropdown: Center, Left, Right, Top, Bottom, Top-Left, Top-Right, Bottom-Left, Bottom-Right. Default: Center. Where the video sits in its window. <sub>VLC option: `align`</sub>

### Snapshots
- **Save to**: folder field with a **Browse** button ("Choose a snapshot folder"). Shown relative to your home folder, e.g. `~/Pictures`. Default: empty, which means your Pictures folder. Where video snapshots are stored. <sub>VLC option: `snapshot-path`</sub>
- **File name prefix**: text field. Default: `vlcsnap-`. Text at the start of every snapshot file name. <sub>VLC option: `snapshot-prefix`</sub>
- **Format**: dropdown: PNG / JPG / TIFF / WebP. Default: PNG. Image format of the snapshots. <sub>VLC option: `snapshot-format`</sub>
- **Size**: dropdown: Same as video / 3840 px wide / 1920 px wide / 1280 px wide / 640 px wide. Default: Same as video. Width of the snapshot. The original width is kept by default. <sub>VLC option: `snapshot-width`</sub>
- **Number files sequentially**: toggle. Default: off. Numbers snapshot files 1, 2, 3… instead of using timestamps. <sub>VLC option: `snapshot-sequential`</sub>
- **Show a preview after capture**: toggle. Default: on. Shows the snapshot in the top-left corner of the screen after it is taken. <sub>VLC option: `snapshot-preview`</sub>

### Advanced Options
- **Video output module**: dropdown of the video output modules, with Automatic first. Default: Automatic (`any`). The method VLC uses to show video. Automatic picks the best available. *(Developer mode only.)* <sub>VLC option: `vout`</sub>
- **Snapshot height (-1: proportional)**: number field. Default: -1. Forces the snapshot height. -1 keeps the original height, and 0 scales it to keep the aspect ratio. *(Developer mode only.)* <sub>VLC option: `snapshot-height`</sub>
- **Deinterlacing filter**: text field. Default: `deinterlace`. The deinterlace module to use. *(Developer mode only.)* <sub>VLC option: `deinterlace-filter`</sub>
- **Custom aspect ratios**: text field. Default: empty. Comma-separated aspect ratios added to the interface's aspect-ratio list. <sub>VLC option: `custom-aspect-ratios`</sub>
- **Custom crop ratios**: text field. Default: empty. Comma-separated crop ratios added to the interface's crop list. <sub>VLC option: `custom-crop-ratios`</sub>
- **Monitor pixel aspect ratio**: text field (placeholder `1:1`). Default: empty. Forces the monitor's pixel aspect ratio. Most monitors have square pixels (1:1). <sub>VLC option: `monitor-par`</sub>
- **Time-shift buffer size**: the same setting as Playback > Advanced Options, repeated here.

---

← [Playback](Settings-Playback) · [All settings](Settings) · [Audio](Settings-Audio) →
