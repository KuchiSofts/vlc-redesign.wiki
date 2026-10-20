# Settings: Network

**⋯ → Settings → Network** (or <kbd>Ctrl</kbd>+<kbd>P</kbd>). Buffering of network streams, a proxy, and the security of encrypted connections.

![Settings: Network](images/settings-network.png)

Rows under **Advanced Options** are in the collapsed bar at the bottom of the page. Rows marked *Developer mode only* appear there once **Developer mode** is on ([General](Settings-General)). See [how the Settings window works](Settings).

### Buffering
- **Buffering**: dropdown: Lowest latency / Low / Normal / High / Custom. Default: Normal. It sets the four caching values below together (local files / discs / network / live capture, in ms):
  - Lowest latency: 100 / 100 / 150 / 100
  - Low: 300 / 150 / 500 / 150
  - Normal (VLC defaults): 1000 / 300 / 1000 / 300
  - High: 3000 / 1000 / 3000 / 1000
  
  Custom lets you type them. *[no tooltip]*
- **Local files**: number field, in ms. Default: 1000. Caching for local files. *(Editable only when Buffering = Custom. Otherwise dimmed and empty.)* <sub>VLC option: `file-caching`</sub>
- **Discs**: number field, in ms. Default: 300. Caching for optical media. *(Custom only.)* <sub>VLC option: `disc-caching`</sub>
- **Network streams**: number field, in ms. Default: 1000. Caching for network resources. *(Custom only.)* <sub>VLC option: `network-caching`</sub>
- **Live capture**: number field, in ms. Default: 300. Caching for cameras and microphones. *(Custom only.)* <sub>VLC option: `live-caching`</sub>

### Proxy
*(Windows only.)*
- **HTTP proxy**: text field. Placeholder: "System proxy". Default: empty. HTTP proxy to use, in the form `http://[user@]myproxy.mydomain:myport/`. When empty, VLC uses the system proxy. <sub>VLC option: `http-proxy`</sub>
- **HTTP proxy password**: password field. Default: empty. Password for the HTTP proxy, if it needs one. <sub>VLC option: `http-proxy-pwd`</sub>

### Security
- **Verify certificates against the system trust store**: toggle. Default: on. Trusts the root certificates in the operating system's trust store to authenticate TLS (HTTPS) connections. <sub>VLC option: `gnutls-system-trust`</sub>
- **Cipher preference**: dropdown: Fastest / Balanced / Secure (128-bit) / Most secure (256-bit). Default: Balanced. Which ciphers, key exchanges and hash functions TLS prefers. <sub>VLC option: `gnutls-priorities` (`PERFORMANCE` / `NORMAL` / `SECURE128` / `SECURE256`)</sub>

### Advanced Options
- **Connection timeout**: number field, in ms. Default: 5000. Default TCP connection timeout. <sub>VLC option: `ipv4-timeout`</sub>
- **HTTP user agent**: text field. Default: empty (VLC's own). Overrides the application name and version sent to HTTP servers, written as `Name/1.2.3`. <sub>VLC option: `http-user-agent`</sub>
- **Trusted certificates folder**: text field. Default: empty. Also trusts the root certificates stored in this folder to authenticate TLS connections. <sub>VLC option: `gnutls-dir-trust`</sub>

---

← [Library](Settings-Library) · [All settings](Settings) · [Performance](Settings-Performance) →
