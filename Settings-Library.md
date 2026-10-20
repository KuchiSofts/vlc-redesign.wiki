# Settings: Library

**⋯ → Settings → Library** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). How files open and what VLC reads about them (metadata and artwork).

![Settings: Library](images/settings-library.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### Opening Files
- **Only allow one VLC window**: toggle. Default: off. Files opened from the file manager play in the already-running VLC instead of starting a new one. *(Windows, and Linux with D-Bus.)* <sub>VLC option: `one-instance`</sub>
- **Apply to files opened from the file manager**: toggle. Default: on. Uses only one instance when VLC is started from the file manager. *(Dimmed unless "Only allow one VLC window" is on.)* <sub>VLC option: `one-instance-when-started-from-file`</sub>
- **Add to the playlist instead of replacing it**: toggle. Default: off. In one-instance mode, adds items to the play queue and keeps playing the current item. *(Dimmed unless "Only allow one VLC window" is on.)* <sub>VLC option: `playlist-enqueue`</sub>
- **When opening a folder**: dropdown: Only this folder / Include subfolders / Include and expand subfolders. Default: Include subfolders. Whether subfolders appear in the play queue, and whether they are expanded straight away or on first play. <sub>VLC option: `recursive` (`none` / `collapse` / `expand`)</sub>
- **Show hidden files**: toggle. Default: off. Includes hidden files (e.g. names starting with ".") when opening folders. <sub>VLC option: `show-hiddenfiles`</sub>

### Metadata & Artwork
- **Fetch titles and artwork**: dropdown: From the file only / From the file and the internet. Default: From the file only. <sub>VLC option: `metadata-network-access` (the same setting as Privacy > "Fetch titles and cover art from the internet")</sub>
- **Use the media library**: toggle. Default: on. *Applies after a restart.* Starts the media library when VLC asks for it. Turn it off to browse without indexing your media. Takes effect after a restart. <sub>VLC option: `media-library-enabled`</sub>

### Advanced Options
- **Read media information automatically**: toggle. Default: on. Reads items added to the play queue in advance to get their metadata. <sub>VLC option: `auto-preparse`</sub>
- **Ignored file extensions**: text field. Default: `m3u,db,nfo,ini,jpg,jpeg,ljpg,gif,png,pgm,pgmyuv,pbm,pam,tga,bmp,pnm,xpm,xcf,pcx,tif,tiff,lbm,sfv,txt,sub,idx,srt,cue,ssa`. Comma-separated extensions that are not added to the play queue when opening a folder. <sub>VLC option: `ignore-filetypes`</sub>

---

← [Subtitles](Settings-Subtitles) · [All settings](Settings) · [Network](Settings-Network) →
