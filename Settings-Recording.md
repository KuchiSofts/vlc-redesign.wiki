# Settings: Recording

**⋯ → Settings → Recording** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). Where recordings go, casting to other devices, and streaming.

![Settings: Recording](images/settings-recording.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### Recording
- **Save recordings to**: folder field with a **Browse** button ("Choose a recording folder"). Default: empty, which means your Videos folder (shown e.g. as `~/Videos`). Folder where recordings are stored. <sub>VLC option: `input-record-path`</sub>
- **Record without re-encoding when possible**: toggle. Default: on. Records the input stream as it is when possible, instead of going through the stream output. <sub>VLC option: `input-record-native`</sub>

### Casting
- **Discover cast devices**: toggle. Default: on. Looks for cast devices on the local network when the Renderer menu opens. <sub>Interface setting: `redesign/discover-cast-devices`</sub>
- **Cast quality**: dropdown: High / Medium / Low / Low CPU. Default: Medium (Low on ARM devices). Trades conversion speed against quality and bandwidth when VLC has to convert media for a Chromecast. *(Needs the Chromecast module.)* <sub>VLC option: `sout-chromecast-conversion-quality`</sub>

### Streaming
- **Play locally while streaming**: toggle. Default: off. Also plays the stream locally while streaming it. <sub>VLC option: `sout-display`</sub>
- **Include audio**: toggle. Default: on. Sends the audio to the stream output. <sub>VLC option: `sout-audio`</sub>
- **Include video**: toggle. Default: on. Sends the video to the stream output. <sub>VLC option: `sout-video`</sub>
- **Include subtitles**: toggle. Default: on. Sends the subtitle streams to the stream output. <sub>VLC option: `sout-spu`</sub>
- **Encoding preset**: dropdown: Ultra fast / Super fast / Very fast / Faster / Fast / Medium / Slow / Slower / Very slow / Placebo. Default: Medium. Speed and quality preset of the x264 (H.264) encoder used when streaming or converting. *(Needs the x264 module.)* <sub>VLC option: `sout-x264-preset`</sub>
- **Tuning**: dropdown: None / Film / Animation / Grain / Still image / PSNR / SSIM / Fast decoding / Zero latency. Default: None. x264 tuning for the kind of content. *(Needs the x264 module.)* <sub>VLC option: `sout-x264-tune`</sub>

### Advanced Options
- **Send Dolby audio as is**: toggle. Default: off. Passes (E)AC-3 audio to the cast device unconverted. Leave it off if your receiver does not support Dolby. <sub>VLC option: `sout-chromecast-audio-passthrough`</sub>
- **Cast HTTP port**: number field. Default: 8010. Port of the local server used to stream media to the Chromecast. <sub>VLC option: `sout-chromecast-http-port`</sub>
- **Keep the stream output open between items**: toggle. Default: off. Keeps a single stream output open across several play-queue items. <sub>VLC option: `sout-keep`</sub>

---

← [Performance](Settings-Performance) · [All settings](Settings) · [Extensions](Settings-Extensions) →
