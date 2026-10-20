# Settings: Controls

**⋯ → Settings → Controls** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). Keyboard shortcuts, the jump lengths of the skip buttons, the mouse wheel and remotes.

![Settings: Controls](images/settings-controls.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### Keyboard Shortcuts
- **Defaults**: button **Edit Keyboard Shortcuts**. Opens the Keyboard Shortcuts editor (`qml/ShortcutsDialog.qml`). The editor has:
  - a search field ("Search Keyboard Shortcuts...") and a scope dropdown: All Fields / Action / Hotkey / Global Hotkey;
  - a table with the columns Action / Hotkey / Global Hotkey, grouped into Basic, Playback, Audio, Video, Subtitles and Navigation;
  - key "chips" in each cell. Click a cell to add a key ("Press a key combination to add to …", Esc cancels). If the key is already used, you get "This key is assigned to … Replace that assignment?" with Unset / Cancel / Replace. Each chip has an × to remove it;
  - a **Save** button. After saving, VLC says "Restart VLC to use the new keyboard shortcuts."
- **Reset all shortcuts**: button **Reset**. Asks "Reset all shortcuts?" ("Local and global shortcuts will return to VLC defaults when you save."), with Cancel / Reset all.

### Skip Amounts
- **Very short skip**: number field, in seconds. Default: 3 s. Length of the "very short" jump shortcuts. <sub>VLC option: `extrashort-jump-size`</sub>
- **Short skip**: number field, in seconds. Default: 10 s. Length of the "short" jump shortcuts. <sub>VLC option: `short-jump-size`</sub>
- **Medium skip**: number field, in seconds. Default: 60 s. Length of the "medium" jump shortcuts. <sub>VLC option: `medium-jump-size`</sub>
- **Long skip**: number field, in seconds. Default: 300 s. Length of the "long" jump shortcuts. <sub>VLC option: `long-jump-size`</sub>

### Mouse
- **Single click on the video**: dropdown: Play / Pause, Nothing, Play / Pause on release. Default: Play / Pause. Controls how pausing on a mouse click is handled. <sub>VLC option: `mouse-pause-policy` (`auto` / `disabled` / `pause-on-released`)</sub>
- **Double click on the video**: dropdown: Nothing / Toggle fullscreen. Default: Toggle fullscreen. What a double click on the video does. <sub>Interface setting: `redesign/double-click-action`</sub>
- **Scroll wheel**: dropdown: Nothing / Volume / Seek. Default: Volume. What the vertical mouse wheel controls. <sub>VLC option: `hotkeys-y-wheel-mode`</sub>
- **Horizontal scroll**: dropdown: Nothing / Volume / Seek. Default: Seek. What the horizontal wheel or tilt controls. <sub>VLC option: `hotkeys-x-wheel-mode`</sub>
- **Reverse scroll direction**: toggle. Default: off. Stored by setting the wheel modes above to "position control reversed". Wheels set to Seek go backwards when turned forwards. Wheels set to Volume are not affected.

### Remotes
- **Web remote control**: toggle. Default: off. Adds or removes `http` in `extraintf`. *Applies after a restart.* Lets a web browser control VLC. If it is on but no password is set, an orange warning appears: "Set a web remote password in the Advanced Options: the remote stays locked without one."
- **Port**: number field. Default: 8080. *Applies after a restart.* The TCP port the web remote listens on. Ports below 1025 are usually restricted by the operating system. *(The field is shown empty while Web remote control is off.)* <sub>VLC option: `http-port`</sub>
- **Scroll wheel**, **Horizontal scroll**, **Reverse scroll direction**: the same three settings as under Mouse, repeated here.

### Advanced Options
- **Handle mouse clicks in the video**: toggle. Default: on. Lets VLC react to mouse clicks on the video. <sub>VLC option: `mouse-events`</sub>
- **Web remote password**: password field. Default: empty. *Applies after a restart.* The single password that protects the web remote. The remote stays locked without one. <sub>VLC option: `http-password`</sub>
- **Web remote address**: text field. Default: empty, which means every local network address. *Applies after a restart.* An IP address (e.g. `127.0.0.1`) or host name (e.g. `localhost`) restricts the web remote to one network interface. <sub>VLC option: `http-host`</sub>
- **Ignore the volume keys of the keyboard**: toggle. Default: on. On: the keyboard's volume up, volume down and mute keys always change the system volume. Off: they change VLC's volume while VLC is focused. *(Windows only.)* <sub>VLC option: `qt-disable-volume-keys`</sub>

---

← [Privacy](Settings-Privacy) · [All settings](Settings) · [Playback](Settings-Playback) →
