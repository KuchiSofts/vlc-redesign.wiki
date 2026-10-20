# Settings: Privacy

**⋯ → Settings → Privacy** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). What VLC remembers (recent media, resume points), what it fetches from the network, and Last.fm.

![Settings: Privacy](images/settings-privacy.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### History
- **Save recently played items**: toggle. Default: on. Keeps a list of recently played media. <sub>VLC option: `save-recentplay`</sub>
- **Remember the playback position**: toggle. Default: on. Linked to `restore-playback-pos`: off = Never, on = Ask (or Always if that was already chosen on the Playback page). Lets VLC continue the media where you left off.
- **Never remember items matching**: text field. Default: empty. A regular expression. Items whose address or name matches it are left out of the history, and their playback position is not saved. <sub>Interface setting: `redesign/recentplay-filter`</sub>
- **Clear history now**: button **Clear**. Asks "Clear playback history?" ("Recently played items will be removed from the media library."), then removes the recently played items of the media library. *(The button is disabled when the media library is unavailable. The tooltip then says "Media library unavailable".)*

### Network
- **Fetch titles and cover art from the internet**: toggle. Default: off. Lets VLC look up missing metadata and artwork online. This is the same setting as "Fetch titles and artwork" on the Library page. <sub>VLC option: `metadata-network-access`</sub>
- **Submit played tracks to last.fm**: toggle. Default: off. Adds or removes the `audioscrobbler` module in `extraintf` (and `control`). Sends the titles of the tracks you play to your Last.fm profile. Takes effect after restarting VLC. *(This row and the three below appear only when the Last.fm (audioscrobbler) module is installed.)*
- **Last.fm username**: text field. Default: empty. The user name of your Last.fm account. *(The field looks empty while submission is off.)* <sub>VLC option: `lastfm-username`</sub>
- **Last.fm password**: password field. Default: empty. The password of your Last.fm account. <sub>VLC option: `lastfm-password`</sub>
- **Last.fm submission URL**: text field. Default: `post.audioscrobbler.com`. The address the played tracks are sent to, for an alternative scrobbler service. <sub>VLC option: `scrobbler-url`</sub>

---

← [Interface](Settings-Interface) · [All settings](Settings) · [Controls](Settings-Controls) →
