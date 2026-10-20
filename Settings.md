# Settings

One window for every option of VLC Redesign: **⋯ → Settings**, or <kbd>Ctrl</kbd>+<kbd>P</kbd>.

![The Settings window](images/settings-general.png)

## The sections

- **[General](Settings-General)**: The look of the app (theme, accent colour, language), updates, logs and the reset button.
- **[Interface](Settings-Interface)**: The window, the control bar, notifications and the system tray, and VLC's classic skins.
- **[Privacy](Settings-Privacy)**: What VLC remembers (recent media, resume points), what it fetches from the network, and Last.fm.
- **[Controls](Settings-Controls)**: Keyboard shortcuts, the jump lengths of the skip buttons, the mouse wheel and remotes.
- **[Playback](Settings-Playback)**: Resuming, playback speed, repeat and shuffle, what happens at the end, seeking and discs.
- **[Video](Settings-Video)**: The video output, the picture (deinterlacing, aspect ratio, cropping, zoom) and snapshots.
- **[Audio](Settings-Audio)**: The audio output, the volume at startup, loudness, the equalizer and audio effects, visualizations.
- **[Subtitles](Settings-Subtitles)**: Subtitle languages and encoding, automatic loading, how subtitles look, timing and on-screen messages.
- **[Library](Settings-Library)**: How files open and what VLC reads about them (metadata and artwork).
- **[Network](Settings-Network)**: Buffering of network streams, a proxy, and the security of encrypted connections.
- **[Performance](Settings-Performance)**: Hardware decoding and the options that keep playback smooth on slow computers.
- **[Recording](Settings-Recording)**: Where recordings go, casting to other devices, and streaming.
- **[Extensions](Settings-Extensions)**: Add-ons (extensions, playlists parsers, skins) and the list of VLC's plugins.

## How the window works

- **Layout.** A search box sits top left, the page title in the middle and a close button (X) on the right. The sidebar has three groups: *App* (General, Interface, Privacy, Controls), *Media* (Playback, Video, Audio, Subtitles, Library) and *System* (Network, Performance, Recording, Extensions). A sidebar entry is disabled when this VLC build has none of that page's options. Extensions is always enabled.
- **No Apply button.** Changes are kept when the window closes (X or Esc). If VLC refuses a change, the window stays open and shows an error bar at the bottom with a **Discard changes** button.
- **Advanced Options.** A collapsible bar at the bottom of every page except Privacy. It always starts closed. Rows marked *(Advanced)* below are inside it.
- **Developer mode.** A toggle on the General page. Rows marked *(Developer mode)* only appear under Advanced Options while it is on. It also adds an **All VLC options** button on General, which opens the classic preferences.
- **[restart].** Once you change one of these rows, a grey note **"Applies after restart"** appears under it.
- **Dimmed rows.** Some rows stay greyed out and inactive until another setting turns them on. Each case is noted below.
- **Availability.** A row only appears if this VLC build has the option behind it. A missing module or platform hides the row. Platform-specific rows are noted below.
- **Search.** The search box looks through every page at once. It matches the label, the section name and the tooltip text. While searching, Advanced and Developer-mode rows are included, but Developer-mode rows still need Developer mode on. The Appearance block, Keyboard Shortcuts (up to 8 matching actions, then "*N* more matching shortcuts / Show all"), Last.fm and Developer mode also show up when their own labels match.

Notation per row: **Label**, then the kind of control, the default, the underlying option key (`vlcrc` option, or `redesign/...` for settings the interface stores in its own Qt settings file), and what it does.

## Behind the scenes

Some rows write several VLC options at once (for example *Night mode* sets the compressor). Everything is saved in VLC's own settings file (`vlcrc`) or, for the redesign's own settings, in `vlc-qt-interface.ini`, both in the `portable` folder next to `vlc.exe`.

