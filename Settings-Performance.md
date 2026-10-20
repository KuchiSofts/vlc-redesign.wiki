# Settings: Performance

**⋯ → Settings → Performance** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). Hardware decoding and the options that keep playback smooth on slow computers.

![Settings: Performance](images/settings-performance.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### Decoding
- **Hardware-accelerated decoding**: dropdown: Automatic / Disabled, plus the hardware decoder devices available on the system. Default: Automatic. Allows hardware decoding when available. <sub>VLC option: `dec-dev`</sub>
- **Video post-processing**: dropdown: Off / Lowest / Low / Medium / High / Higher / Highest. Default: Off. and the `postproc` entry in `video-filter`. Improves the picture of poorly encoded videos, at the cost of processing power. <sub>VLC option: `postproc-q` (level 1–6)</sub>
- **Skip the H.264 loop filter**: dropdown: Never / Non-reference frames / Bidirectional frames / Non-key frames / Always. Default: Never. Skipping the loop (deblocking) filter usually lowers quality but gives a big speed-up for high-definition streams. <sub>VLC option: `avcodec-skiploopfilter`</sub>
- **Decoding threads**: number field. Default: 0 (automatic). Number of threads used for decoding. <sub>VLC option: `avcodec-threads`</sub>

### Smooth Playback
- **Drop frames when the system can't keep up**: toggle. Default: on. Drops frames that arrive after their display time. <sub>VLC option: `drop-late-frames`</sub>
- **Give VLC real-time priority**: toggle. Default: off. Raises the process priority so other programs disturb playback less. In rare cases it can make the whole system unresponsive. *(Windows only.)* <sub>VLC option: `high-priority`</sub>
- **Process priority**: dropdown: Normal / Above normal / High / Below normal / Idle. Default: Normal. How much processor time the system gives VLC compared with other programs. *(Takes effect on Windows.)* <sub>Interface setting: `redesign/process-priority`</sub>
- **Rescan plugins**: button **Rescan**. Rebuilds VLC's plugin cache (runs `vlc-cache-gen` on the plugins folder) for the next start. If that is not possible, it shows "The plugins can not be rescanned on this installation."

### Advanced Options
*Developer* heading:
- **Encoder**: dropdown: Automatic, then the video encoder modules. Default: Automatic (`none`). The video encoder used when converting or transcoding. <sub>VLC option: `sout-transcode-venc`</sub>
- **Decoder**: dropdown: Automatic (plus a custom list already set). Default: Automatic (`any`). Codecs VLC tries first. Only for advanced users, because a wrong value can break playback of all your streams. <sub>VLC option: `codec`</sub>
- **Clock synchronisation**: dropdown: Default / Disable / Enable. Default: Default. Can turn off input clock synchronisation for real-time sources. Try it if network streams play jerkily. <sub>VLC option: `clock-synchro`</sub>
- **Clock jitter**: number field, in ms. Default: 5000. Maximum input delay jitter the synchronisation tries to compensate. <sub>VLC option: `clock-jitter`</sub>
- **Clock reference averaging**: number field. Default: 40. Clock reference average counter. Set it to 10000 for PVR or very irregular sources. <sub>VLC option: `cr-average`</sub>

---

← [Network](Settings-Network) · [All settings](Settings) · [Recording](Settings-Recording) →
