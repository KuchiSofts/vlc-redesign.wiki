# Audio and video

## The effects window

The **Audio** button of the control bar (the waveform icon) opens **Effects**, with an *Audio* and a *Video* tab. Changes
apply while you watch; **Save** keeps them, **Cancel** puts everything back as it was.

| Audio | Video |
|---|---|
| ![Effects: audio](images/effects-audio.png) | ![Effects: video](images/effects-video.png) |

### Audio

| Effect | |
|---|---|
| **Equalizer** | Ten bands and a preamp, with presets (Flat, Classical, Club, Dance, Full bass, Headphones, Large Hall, Live, Party, Pop, Reggae, Rock, Ska, Soft, Techno…) |
| **Compressor** | Brings loud and quiet sounds closer together |
| **Spatializer** | A room effect |
| **Stereo Widener** | A wider stereo image |

Each one is turned on with its toggle; **Expand Settings** shows its own sliders.

### Video

Three groups: **Essential** (image adjustment, sharpen, debanding, film grain), **Crop**, and **Colors**. **Open
synchronization** sets the audio and subtitle delays.

## Tracks

The **Subtitles** button of the control bar opens the tracks menu: the video, audio and subtitle tracks, the audio output
device, the audio delay, the playback speed, chapters and bookmarks ([Subtitles](Subtitles#the-tracks-menu)).
<kbd>B</kbd> cycles the audio tracks, <kbd>Shift</kbd>+<kbd>A</kbd> the output devices.

## Volume

The cone-shaped volume slider goes up to 200 % (**Settings → Audio → Maximum volume** goes up to 300 %). The mouse wheel
over the video, <kbd>↑</kbd>/<kbd>↓</kbd> and <kbd>Ctrl</kbd>+<kbd>↑</kbd>/<kbd>↓</kbd> change it, <kbd>M</kbd> mutes.
**Startup volume** chooses between the last volume you used and a fixed one.

## More in Settings

**[Settings → Audio](Settings-Audio)**

- **Loudness**: *Normalize loudness* evens out loud and quiet passages; **Night mode** compresses the sound for quiet
  listening (8:1, −30 dB, +9 dB, and it gives the previous compressor settings back when turned off); replay gain per
  track or album.
- **Effects**: equalizer (with the full 10-band panel and two-pass), spatial audio (including headphone
  virtualization, 4.0, 5.1, 7.1), stereo widening, compressor, pitch shift (±12 semitones), chorus/flanger, karaoke.
- **Visualization**: spectrum and other visualizers while music plays. The music view also offers a *waveform*
  visualization.

**[Settings → Video](Settings-Video)**

- **Picture**: hue, brightness, contrast, saturation and gamma, previewed live while a video plays.
- **Deinterlacing**, **aspect ratio**, **crop**, **zoom** and the position of the video in the window.
- **Snapshots**: folder, file name, format (PNG, JPG, TIFF, WebP), size, and a preview after each capture
  (<kbd>Shift</kbd>+<kbd>S</kbd> takes one).
- **Play video as desktop wallpaper**.

## HDR

The **HDR** button (add it with [Customize the player](Customize-the-Player)) chooses the HDR output: **Auto**, **Off**,
**HDR10** or **HLG**. It needs the libplacebo video output and an HDR display.

## Performance

**[Settings → Performance](Settings-Performance)**: hardware-accelerated decoding (automatic by default), dropping frames
when the computer can't keep up, post-processing, and the decoding threads.
