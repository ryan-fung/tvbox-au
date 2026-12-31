# tvbox-au

Clean, zero-`.jar` **FongMi 影视 / TVBox** configuration tuned for Australia, containing only verified HTTPS MacCMS (`type: 1`) VOD sources and an Australian-reachable Hong Kong / Mandarin Live TV playlist.

## Config URLs

### FongMi 影视 (Android / Fire TV)

Paste into **FongMi → Settings → VOD/Config URL**:

```text
https://raw.githubusercontent.com/ryan-fung/tvbox-au/main/tvbox.json
```

### ZyPlayer / `zyfun` (Windows / macOS / Linux)

Download **`zyfun-win-3.4.7-x64-setup.exe`** (or the latest release) from [`Hiram-Wong/zyfun` Releases](https://github.com/Hiram-Wong/zyfun/releases).

Paste into **`zyfun` → Settings → Data Mange → Data Import → Complete** *(choose **Override** on a fresh install)*:

```text
https://raw.githubusercontent.com/ryan-fung/tvbox-au/main/zyplayer.json
```

*(Built directly against `zyfun` v3.4.7's `contentToStandard` schema: uses `site` / `iptv` / `setting` with valid UUIDv4 IDs, sets UI language to `en-US`, and pins `Feifan (Primary)` and `HK & CN Live TV` as defaults.)*

Alternatively, `zyfun` can also import `tvbox.json` directly via **Settings → Data Mange → Data Import → Simple → Tvbox**.

Yes — GitHub repositories must be **public** for `raw.githubusercontent.com` to be fetched directly without a token.

### English UI Labels

- Source names (`sites[].name`) and the Live TV playlist name (`lives[].name`) are renamed to clean English labels for easy navigation on Fire TV.
- **`sites[].categories[]` must stay in Chinese** because FongMi matches them literally against each upstream MacCMS API's `class[].type_name` (renaming them would hide/empty the category tabs).
- Movie/drama titles and live channel names inside the `.m3u` playlist also come directly from the upstream feeds.

## What's Inside (verified from Australia, 2026-12-31)

- **No `.jar` spider binary** — faster startup, no third-party Java code running on Fire TV, and no broken spider updates.
- **No third-party `playurl` parser proxies** — all VOD sources return direct `.m3u8` HLS playlists.
- **Adult/clutter categories excluded** from `categories` browse tabs (`伦理`, `理论片`, `港台三级`, `擦边短剧`, `两性课堂`, `写真热舞`, etc.), with **HK / KR / CN dramas ordered first**. *(Note: global search still queries the upstream APIs directly.)*
- **Deduplicated CDNs** — each entry uses a distinct video segment CDN.

### VOD Sources (`type: 1`, HTTPS)

| Display Name | Upstream | API | Segment CDN | Notes |
| --- | --- | --- | --- | --- |
| `Feifan (Primary)` | `非凡资源` | `https://ffzy1.tv/api.php/provide/vod/` | `vod.ffzy-bofang.com` | Primary default; clean MPEG-TS (`0x47`), ~0.9s m3u8 TTFB |
| `Baofeng` | `暴风影音` | `https://app.bfzyapi.com/api.php/provide/vod/` | `v.fengbao14.com` | Clean MPEG-TS (`0x47`), ~1.0–1.2s m3u8 TTFB |
| `DYTT` | `电影天堂` | `https://caiji.dyttzyapi.com/api.php/provide/vod/` | `svip.dyttai.com` | Clean MPEG-TS (`0x47`), ~1.1–1.8s m3u8 TTFB |
| `Taopian` | `淘片采集` | `https://taopianapi.com/cjapi/mc/vod/json.html` | `sd8.taopianplay1.com:43333` | Clean MPEG-TS (`0x47`), ~1.4–1.9s m3u8 TTFB |
| `Suoni (4K & Classics)` | `索尼资源` | `https://suoniapi.com/api.php/provide/vod/` | `snv15.tscjzy.com` | Clean MPEG-TS (`0x47`), fast API (197 ms); includes `邵氏电影` & `4K电影` |
| `Hongniu (Backup)` | `红牛资源` | `https://www.hongniuzy2.com/api.php/provide/vod/` | `hnts.ymuuy.com:65` | Fallback; standard AES-128 HLS (`enc.key` verified HTTP 200) |

### Live TV

- `https://iptv.gaoops.top/sanwang/live.m3u` — verified from AU (HTTP 200, 120–526 ms) for `TVB Jade`, `TVB翡翠台`, `TVB无线新闻`, `TVB明珠台`, `TVB J1`, `ViuTV1`, `ViuTV6`, `HOY TV`, and `凤凰香港`.

## Intentionally Excluded

- **`百度采集` (`api.apibdzy.com`)**: Fast, and its raw segment bytes decode via `ffprobe` as valid 1080p H.264 + AAC MPEG-TS after a 75-byte fake JPEG header (`ffd8ffe0...ffd9`). However, because its playlist uses `.jpeg` segment URLs, strict `ffmpeg`/`ijkplayer` HLS demuxers reject it (`URL ...index0.jpeg is not in allowed_segment_extensions`). Excluded by default for zero-surprise playback on Fire TV.
- **`XBPQ` sites (`韩剧高清`, `耐看电影`, `来看点播`) & `fty.jar`**: The rule JSONs loaded on GitHub, but their target domains failed from AU (`hanjulao.com` → HTTP 403, `nkvod.com` and `lkvod.us` → self-signed TLS cert errors).
- **Blocked/dead CMS APIs**: `新浪`, `光速`, `天涯`, `极速`, `火狐`, `虎牙` (`RemoteDisconnected`), `量子` (`404`), `柚子` (`403`), `小胡` / `四九` / `奇虎` / `可可` (DNS fail).
- **Duplicate mirrors**: `ffzy.tv` (same CDN as `ffzy1.tv`), `bfzyapi.com` (same CDN as `app.bfzyapi.com`), `sdzyapi.com` (same `tscjzy.com` backend as `suoniapi.com`).
