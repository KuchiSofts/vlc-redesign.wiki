# Settings: Interface

**⋯ → Settings → Interface** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). The window, the control bar, notifications and the system tray, and VLC's classic skins.

![Settings: Interface](images/settings-interface.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### Skin
*(This section appears only in builds that include the skins2 interface.)*
- **Use a custom skin**: toggle. Default: off. *Applies after a restart.* Starts VLC with the skin chosen below instead of this interface. <sub>VLC option: `intf` (on = `skins2`)</sub>
- **Skin file**: file-path field with a **Browse** button (filter "Skin files (*.vlt *.wsz *.xml)"). Default: empty. *Applies after a restart.* The skin file to use. <sub>VLC option: `skins2-last`</sub>
- **Show the fullscreen controls of the skin**: toggle. Default: on. *Applies after a restart.* Shows a controller in fullscreen mode when the skins interface is used. *(Dimmed unless "Use a custom skin" is on.)* <sub>VLC option: `qt-fs-controller`</sub>

### Window
- **Play video inside main window**: toggle. Default: on. Embeds the video in the main interface instead of opening a separate video window. <sub>VLC option: `embedded-video`</sub>
- **Resize window to fit video**: dropdown: Never / Always. Default: Never. *Applies after a restart.* With Always, the interface resizes to the native video size. With Never, the video fits the window you have. <sub>VLC option: `qt-video-autoresize`</sub>
- **Remember window size and position**: toggle. Default: on. Opens the window where it was when VLC was closed. <sub>Interface setting: `redesign/remember-window-geometry`</sub>
- **Keep window above other windows**: toggle. Default: off. Always places the video window on top of other windows. <sub>VLC option: `video-on-top`</sub>
- **Show window decorations**: toggle. Default: off on Windows, on elsewhere. On uses the system title bar. Off removes it and moves the window buttons into the interface (client-side decoration). <sub>VLC option: `qt-titlebar`</sub>
- **Show the file name in the title bar**: toggle. Default: on. *Applies after a restart.* Shows the name of the playing song or video in the window title. <sub>VLC option: `qt-name-in-title`</sub>
- **Open fullscreen on**: dropdown: Current screen, then "Screen 1 (name)", "Screen 2 (name)" and so on. Default: Current screen. Which monitor fullscreen video uses, instead of the screen the interface is on. <sub>VLC option: `qt-fullscreen-screennumber`</sub>

### Playback Controls
- **Start in compact mode**: toggle. Default: off. Starts VLC in the minimal view, without menus. <sub>VLC option: `qt-minimal-view`</sub>
- **Auto-hide the controls**: dropdown: Always / In fullscreen only. Default: In fullscreen only. With "In fullscreen only", the control bars sit above and below the video in a window and only hide in fullscreen. With "Always", they float over the video and hide in windowed mode too. <sub>VLC option: `qt-pin-controls` (In fullscreen only = pinned)</sub>
- **Hide after**: slider from 0 s to 10 s in 0.5 s steps. Default: 1 s. How long the mouse must be still before the cursor and the controls hide. <sub>VLC option: `mouse-hide-timeout`</sub>

### Notifications and System Tray
- **Show a system tray icon**: toggle. Default: on. *Applies after a restart.* Shows a VLC icon in the system tray for basic playback control. <sub>VLC option: `qt-system-tray`</sub>
- **Start minimized to the tray**: toggle. Default: off. VLC starts with only an icon in the taskbar or tray. <sub>VLC option: `qt-start-minimized`</sub>
- **Show a popup when the track changes**: dropdown: Never / When minimized / Always. Default: When minimized. *Applies after a restart.* Shows a notification with the artist and track name when the playing item changes. <sub>VLC option: `qt-notification`</sub>
- **Popup duration**: slider from 0 s to 10 s in 0.5 s steps. Default: 3 s. How long the track-change popup stays on screen. <sub>Interface setting: `redesign/notification-duration`</sub>

### Advanced Options
- **Window opacity**: slider from 10 % to 100 %. Default: 100 %. *Applies after a restart.* Opacity of the main interface, play queue and extended panel. Only works on Windows and on X11 with compositing. <sub>VLC option: `qt-opacity`</sub>
- **Pause video when window is minimized**: toggle. Default: off. *Applies after a restart.* Pauses playback automatically when the window is minimized. <sub>VLC option: `qt-pause-minimized`</sub>
- **Bring VLC to the front when playback starts**: dropdown: Never / Video / Audio / Audio and video. Default: Video. Shows and raises the interface automatically when playback of that kind of media starts. <sub>VLC option: `qt-auto-raise`</sub>
- **Show the VLC cone when there is no video**: toggle. Default: on. Shows the background cone or the current album art when no video is playing. Turn it off to avoid screen burn-in. <sub>VLC option: `qt-bgcone`</sub>
- **Show the file browser inside the open dialog**: toggle. Default: off. Embeds the file browser in the Open dialog instead of using the system file dialog. <sub>VLC option: `qt-embedded-open`</sub>
- **Allow the app icon to change**: toggle. Default: on. Lets the interface change its icon on some occasions, such as a seasonal cone. <sub>VLC option: `qt-icon-change`</sub>
- **Fullscreen controls opacity**: slider from 10 % to 100 %. Default: 80 %. Opacity of the controller shown in fullscreen. <sub>VLC option: `qt-fs-opacity`</sub>
- **Fullscreen controls sensitivity**: three-step slider: Low / Medium / High, stored as 12 / 3 / 1 pixels of mouse movement. Default: Medium (3 px). How far the mouse must move before the fullscreen controls appear. <sub>VLC option: `qt-fs-sensitivity`</sub>

---

← [General](Settings-General) · [All settings](Settings) · [Privacy](Settings-Privacy) →
