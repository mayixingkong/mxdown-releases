# Changelog

## v1.0.13 (build 15) — 2026-12-28

**Requirements**: Android 7.0+ (`arm64-v8a`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **Cross-Origin Nested Iframe & Embedded Video Detection** — Unwraps multi-layer cross-origin video players (such as Yandex Video Search previews embedding VK/YouTube/Dailymotion/Bilibili, Embedly wrappers, and Cryprox-obfuscated preview pages) via config-driven `embedRules`, sub-frame self-reporting, silent background prefetching, cross-site API promotion, and accurate sub-frame/embed thumbnail matching
- **Lossless Pause & Range Resume for DASH/HLS** — Routes single-file on-demand DASH streams through multi-part HTTP Range downloads with exact total size and percentage progress, preserves unencrypted partial `.seg.tmp` segments across pauses for Range resume on multi-segment HLS/DASH, fixes concurrent byte-counter races, and persists `http.json` cleanly when pausing sequential downloads
- **Merging/Saving Phases & Faster 100% Finalization** — Shows localized **Merging…** and **Saving…** states (all 15 languages) in the download list, detail view, and foreground notification while immediately clearing download speed at 100%; removes the redundant `-movflags +faststart` full-file rewrite pass during FFmpeg remuxing and uses chunked `FileChannel.transferTo` when saving to `MediaStore`
- **Extraction Speed & Diagnostics Polish** — Skips redundant VK secondary manifests during yt-dlp extraction, maps YouTube `c=TVHTML5` and `c=WEB_EMBEDDED_PLAYER` 403 tags back to `tv_samsung`/`tv_downgraded`/`web_embedded` for cleaner client switching, and cleanly classifies Cloudflare anti-bot challenges in extraction diagnostics

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `52.3 MB` (`54,850,963` bytes)
- **APK SHA-256**: `a54081354034fb6515d1797477ff3b30267ab6ad69132cc3608e1ab2c8ca4004`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/a54081354034fb6515d1797477ff3b30267ab6ad69132cc3608e1ab2c8ca4004
- **Official website**: https://mxdown.cc/
- **APKPure**: https://apkpure.com/p/cc.mxdown.play.full

---

## v1.0.12 (build 14) — 2026-12-25

**Requirements**: Android 7.0+ (`arm64-v8a`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **Fixed Landscape Fullscreen Exit Crash** — Prevents an `IllegalArgumentException` in the built-in player (`PlayerActivity.applyStageHeight`) when exiting fullscreen or pressing Back on vertical/square videos during landscape-to-portrait transitions
- **Reliable Saving for `#`-Prefixed & Collision-Prone Filenames** — Strips leading `#` characters during filename sanitization and extends 3-stage `MediaStore` fallback recovery to the final `IS_PENDING = 0` commit step so completed downloads are never lost to ROM `Failed to build unique file` errors
- **Multi-Host HLS 403 Header Negotiation & Hex AES-128 Keys** — Tracks adaptive 403 `Referer`/`Origin` fallback profiles independently per CDN host (so cross-domain HLS/DASH segments negotiate headers even after the playlist host succeeded), and adds support for whitespace-padded and 32-char ASCII hex-encoded HLS `AES-128` keys
- **Cleaner Deep Extraction & Diagnostics** — Hides redundant manual **Try deep extraction** prompts on social feed root homepages and unsupported DRM music hosts, properly classifies preflight storage-full errors as `out_of_space`, and filters expected environment failures out of Crashlytics non-fatals while keeping full Analytics reporting

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `52.3 MB` (`54,827,743` bytes)
- **APK SHA-256**: `f20a8e98cec2c1060459d83483a46f85a0b2acc642c02e38a8845c3f46e2d5d1`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/f20a8e98cec2c1060459d83483a46f85a0b2acc642c02e38a8845c3f46e2d5d1
- **Official website**: https://mxdown.cc/
- **APKPure**: https://apkpure.com/p/cc.mxdown.play.full

---

## v1.0.11 (build 13) — 2026-12-20

**Requirements**: Android 7.0+ (`arm64-v8a`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **Seamless YouTube 403 Auto-Recovery (Audio & Video)** — Fixes pure-audio (M4A) downloads failing on YouTube HTTP 403 by refreshing audio-only tasks and automatically switching away from blocked player clients (including recovering previously saved tasks); preserves 2K/4K resolution via WebView/full-pass recovery, supports mid-download cross-mode (`MERGE → HLS`) fallback, adds graded client cooldown tracking (auto-reset on network changes) with page cache writeback, and fast-fails non-retryable YouTube GVS 403 responses for instant client switching
- **Network Drop & Switch Auto-Resume** — Detects offline states and Wi-Fi ↔ 5G / VPN transitions during active downloads, cleanly suspending tasks into a localized **Waiting for network** state (all 15 languages) after a short grace window and silently resuming once connectivity returns, while retrying brief network switches in place without aborting progress
- **Hardened HLS, FFmpeg Remux & Storage Publishing** — Adds automatic HLS playlist self-refresh (preserving completed segments), `4 → 1` concurrency throttling on `429/503`, and `#EXT-X-PLAYLIST-TYPE:VOD` recognition; introduces a 3-stage FFmpeg remux fallback (`+genpts` → AAC MP4 → lossless MKV) for non-standard streams; adds multi-stage `MediaStore` public folder fallbacks, HTTP `416` stale-resume self-healing, and HTTP `401` expired-link refresh
- **Faster Video Detection, Extraction & Casting** — Opens the media sheet immediately (`0ms`) on non-YouTube pages whenever page rules or network sniffing already found playable streams (with a one-tap **Deep extract** button in the sheet footer for full yt-dlp parsing); preserves `Referer`/`Origin`/`Accept-Language`/`Cookie`/`Authorization` headers through compact yt-dlp metadata, speeds up unauthenticated YouTube bot-wall handling and extractor timeouts, decouples support checks from the extraction lock, skips redundant media probes on complete metadata, and forwards headers with 403 fallback profiles during remote TV casting

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `52.3 MB` (`54,827,743` bytes)
- **APK SHA-256**: `813dac926703159452df8417212744cf82105fc75acd3ee35b6b13e60ae52cca`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/813dac926703159452df8417212744cf82105fc75acd3ee35b6b13e60ae52cca
- **Official website**: https://mxdown.cc/

---

## v1.0.10 (build 12) — 2026-12-18

**Requirements**: Android 7.0+ (`arm64-v8a`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **More Reliable YouTube Extraction Across Proxy & Mobile Pages** — Automatically forwards Android's active system HTTP/SOCKS proxy to the bundled yt-dlp extractor (matching WebView and the download engine on Wi-Fi proxy and non-TUN proxy setups); adds automatic `mweb` client fallback when YouTube's TV config omits a player URL (`No player URL available`); enables live WebView `player_response` fallback on extraction errors so videos playing in the built-in browser can still be saved
- **LAN Transfer Timeout Hardening** — Safely isolates idle client socket read timeouts (`SocketTimeoutException`) in the LAN file transfer server so browser preconnects and abrupt disconnects never interrupt the app
- **Complete Anonymous Activation & Extraction Telemetry** — Reports cached prefetch hits for `extract_success` and adds privacy-preserving activation funnel diagnostics (`page_navigated`, `media_sheet_opened`, `download_started`) with zero browsing URLs or search queries and full opt-out / incognito / Private Vault exclusion

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `52.3 MB` (`54,806,679` bytes)
- **APK SHA-256**: `0d261b9333dc7e1174987f0c6dfc7575008afd5db08efc8b05bdd5ce27c819c2`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/0d261b9333dc7e1174987f0c6dfc7575008afd5db08efc8b05bdd5ce27c819c2
- **Official website**: https://mxdown.cc/

---

## v1.0.9 (build 11) — 2026-12-17

**Requirements**: Android 7.0+ (`arm64-v8a`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **LAN File Transfer (Wi-Fi / Hotspot)** — Added built-in LAN transfer to browse, preview, download (single file or streaming ZIP), and upload files directly from any desktop or mobile browser on the same Wi-Fi or hotspot, secured with one-time QR login, 4-digit pairing PIN, and Private Vault isolation; transfer activity cleanly tracks explicit downloads and uploads without video preview range noise
- **Higher Download Success Rate & YouTube 403 Auto-Recovery** — Automatically switches away from blocked YouTube player clients when a download hits HTTP 403 (e.g. `c=VISIONOS` → `ios_producer` → full authenticated pass); forwards captured `Referer`/`Origin`/`Accept-Language` and same-site memory-only session `Cookie`/`Authorization` headers from yt-dlp and WebView sniffing; adds initial 403 3-tier header adaptation, `Range` probe fallback, `Retry-After` backoff, and dynamic 4→1 concurrency throttling on `429/503`
- **Versioned Extraction & Download Diagnostics** — Added structured, privacy-respecting error codes and component version tracking across Firebase Crashlytics (non-fatal grouping by stage/cause) and Analytics while strictly excluding Debug builds, incognito sessions, Private Vault files, and sensitive URL tokens

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `52.3 MB` (`54,806,387` bytes)
- **APK SHA-256**: `0cf91e233bb7febb9c1800758ddd7141e1f718f433af13f5919455316710b4d6`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/0cf91e233bb7febb9c1800758ddd7141e1f718f433af13f5919455316710b4d6
- **Official website**: https://mxdown.cc/

---

## v1.0.8 (build 10) — 2026-12-16

**Requirements**: Android 7.0+ (`arm64-v8a`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **Reliable DLNA Discovery & VPN-Safe Casting** — Rebuilt LAN device discovery with interface-bound active SSDP `M-SEARCH` (non-VPN Wi-Fi/Ethernet `Network` binding) and a passive SSDP `NOTIFY` multicast listener so TVs and PC DLNA receivers (such as Macast) are discovered reliably even with VPNs or firewalls active; hardened LAN proxy routing with peer-subnet IPv4 matching, bounded worker threads, and redacted Private Vault filenames in cast URLs
- **Smart Link Extraction for Shared & Pasted Text** — Pasting or sharing mixed text containing prose, glued CJK text, full-width punctuation, emojis, or bare short-link domains (e.g. Douyin, Kuaishou, Bilibili) into the address bar now cleanly extracts and opens the link with a one-tap option to switch between multiple links or search the original text (localized in all 15 languages)

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `52.2 MB` (`54,688,918` bytes)
- **APK SHA-256**: `1574a4e2c187a862ea6ed851776059aa51dc99a5d0f3db09fd5977e6fbf66aef`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/1574a4e2c187a862ea6ed851776059aa51dc99a5d0f3db09fd5977e6fbf66aef
- **Official website**: https://mxdown.cc/

---

## v1.0.7 (build 9) — 2026-12-15

**Requirements**: Android 7.0+ (`arm64-v8a`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **Embedded QuickJS Fallback for Older Android & Huawei Devices** — Added an embedded QuickJS runtime as an automatic fallback whenever WebView's `JavaScriptSandbox` is unavailable or fails to bind (Android 7–10, Huawei EMUI, and older WebViews < Chromium 109), with `structuredClone` shims and dedicated stack isolation so YouTube challenge solving works reliably across more devices
- **Import Local Folder into My Files** — Added a zero-permission **Import local folder** option (via Android Storage Access Framework, pre-positioned on `Download/MxDown`) to scan and recover existing local videos, audio, and images after reinstalling or migrating devices (localized in all 15 languages)
- **Richer "Report this site" Diagnostics** — Reporting a page after detection or extraction failure now automatically includes full device manufacturer/brand/model, Android version + API level, and the extraction error details to speed up site fixes

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `52.1 MB` (`54,669,034` bytes)
- **APK SHA-256**: `3175cba045869994257574a21bf6ae9e33408cf95661d78eb795d8213a1bdc52`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/3175cba045869994257574a21bf6ae9e33408cf95661d78eb795d8213a1bdc52
- **Official website**: https://mxdown.cc/

---

## v1.0.6 (build 8) — 2026-12-14

**Requirements**: Android 7.0+ (`arm64-v8a`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **37% Smaller APK (`82.4 MB → 51.3 MB`)** — Release builds now ship `arm64-v8a`-only native libraries with Android resource shrinking and 15-locale resource filtering enabled
- **Upgraded `yt-dlp` to `2026.12.12` & Faster Multi-Site Extraction** — Automatic single-video detection across 1,300+ yt-dlp extractors, HTTPS Keep-Alive pooling, YouTube bot-wall WebView `player_response` + PO token fallback, fast JS-less `ios_producer` fallback for Made-for-Kids videos, and smarter background prefetching
- **Faster Downloads & Fixed Pause/Resume (YouTube & Bilibili)** — Capped HTTP Range chunks below 10 MiB to bypass YouTube `googlevideo` throttling; switched range probing to `bytes=0-0` so CDNs such as Bilibili MCDN support multi-connection downloads and lossless pause/resume (including upgrading previously paused tasks in place); cleared stale mirror validators when resuming with refreshed URLs
- **In-Player File Actions Sheet & Redesigned Material 3 Pickers** — Added a **More (`⋮`)** button directly on the video playback screen to open an in-place bottom sheet for sharing, playlist assignment, Private Vault moves, `.m4a` audio extraction, renaming, deleting, and full metadata without leaving the player; redesigned the **Add to playlist** and **Quality picker** sheets with rounded Material 3 cards, thumbnails, and badges
- **Stability & Performance Polish** — Upgraded History & Bookmarks to `RecyclerView` + `DiffUtil`, hardened Private Vault dialog/window protection, and improved Cast, MediaStore publishing, and storage-space handling

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `51.3 MB` (`53,810,013` bytes)
- **APK SHA-256**: `1088d934983226656e59424d0d4168bc76161aa05ad3de6ad06ae99537e1033d`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/1088d934983226656e59424d0d4168bc76161aa05ad3de6ad06ae99537e1033d
- **Official website**: https://mxdown.cc/

---

## v1.0.5 (build 7) — 2026-12-08

**Requirements**: Android 7.0+ (`arm64-v8a` / `x86_64`) · **Zero ads, zero broad storage permissions, optional diagnostics opt-out in Settings.**

### What's New
- **TV Casting (DLNA & Chromecast)** — Cast local videos, audio, and images or web streams straight to smart TVs over Wi-Fi with remote seek/volume controls and local LAN proxy support
- **Private Vault (Biometric Lock)** — Protect private downloads with fingerprint, face, or device screen lock (`BiometricPrompt`), stored in hidden `.nomedia` app-private storage excluded from gallery & cloud backups, with `FLAG_SECURE` anti-screenshot and auto-lock in background
- **Custom Playlists & Upgraded Media3 Offline Player** — Create, rename, and drag-to-reorder public or Private Vault playlists; added Android 12+ Picture-in-Picture (PiP), brightness/volume/double-tap ±10s/hold 2× speed gestures, screen lock, external `.srt` / `.vtt` subtitles, sleep timer, repeat/shuffle modes, and a floating mini playback/cast bar
- **In-App Image Previewer** — Pinch/double-tap zoom, swipe gallery, GIF/WebP animation playback, direct TV casting, share & delete
- **Built-in Ad Blocker & Isolated Incognito Tabs** — Toggleable web ad & pop-up redirect blocker; isolated Chromium Multi-Profile incognito tabs (separate cookies/cache auto-wiped on close + anti-screenshot); address-bar bookmark/history suggestions, swipe-to-close tabs, clipboard link detection & audio-only downloads
- **15 Languages + In-App Language Picker** — Added **Traditional Chinese (`zh-TW`)**, **Japanese (`ja`)**, **Korean (`ko`)**, **French (`fr`)**, **German (`de`)**, **Russian (`ru`)**, **Vietnamese (`vi`)**, **Thai (`th`)**, **Hindi (`hi`)**, and **Turkish (`tr`)** alongside English, Simplified Chinese, Spanish, Portuguese, and Indonesian
- **Refreshed Material 3 UI & Faster YouTube Extraction** — Redesigned home hero, grouped cards, colorful icon badges, reused isolated JS sandbox & YouTube `visitorData` caching, lower 4K merge disk peak (`3× → 2×`), and batch file multi-select

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `82.4 MB` (`86,362,200` bytes)
- **APK SHA-256**: `6705fb9de28d57cb722765d3e0f1c0567f601dcf79a21fe2ae81a16c9adeba6d`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/6705fb9de28d57cb722765d3e0f1c0567f601dcf79a21fe2ae81a16c9adeba6d
- **Official website**: https://mxdown.cc/

---

## v1.0.4 (build 6) — 2026-12-07

**Requirements**: Android 7.0+ (`arm64-v8a` / `x86_64`) · **Zero ads, zero tracking, zero broad storage permissions.**

### What's New
- **Upgraded bundled `yt-dlp` to `2026.12.06` & `yt-dlp/ejs` to `0.9.0`** — Includes the latest YouTube player JS handling rework, updated default player clients, and an additional `web_embedded` fallback
- **Improved EJS solver cache upgrade handling** — Automatically refreshes the cached solver library when `yt-dlp/ejs` updates across app versions so the first YouTube extraction after upgrading works cleanly

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `81.1 MB` (`85,026,892` bytes)
- **APK SHA-256**: `b0dae58e14fe477c40b353933499d9d13611e2be84941a475594544fa7c2dbc7`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/b0dae58e14fe477c40b353933499d9d13611e2be84941a475594544fa7c2dbc7
- **Official website**: https://mxdown.cc/

---

## v1.0.3 (build 5) — 2026-12-03

**Requirements**: Android 7.0+ (`arm64-v8a` / `x86_64`) · **Zero ads, zero tracking, zero broad storage permissions.**

### What's New
- **Upgraded bundled `yt-dlp` to `2026.11.23`** — Includes the latest YouTube player client fixes (`tv` default JS variant, temporary STS workaround, `ios_producer` client)
- **Expanded search engines + Custom search engine** — Added **YouTube**, **Yandex**, **Brave Search**, **Startpage**, **Yahoo**, and **Custom (`%s` URL template)** with domain subtitles in Settings
- **Refreshed home shortcuts with bundled high-res brand icons** — Replaced legacy shortcuts with the most popular supported video/social platforms (locale-aware defaults), using crisp offline icons with zero network calls on the home screen
- **Leaner APK & cleaner manifest** — Removed residual AdMob/WorkManager/Room dependencies (~1.6 MB smaller APK, faster cold start) and stripped transitive `WRITE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE` declarations
- **Download engine, browser & player stability** — Streaming HLS/DASH segment writes (removes 64 MB segment memory cap), hardened redirect/cookie & WebView origin checks, RecyclerView migration for **My Files**, **Completed Downloads**, and the **Player Queue**, plus Edge-to-Edge & back-to-exit-fullscreen fixes in the built-in player

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `81.1 MB` (`85,007,624` bytes)
- **APK SHA-256**: `e4af3c6444b54d0f5454de88d6fce60babf07c892c27d6f9dc5c5f28c73ae6e2`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/e4af3c6444b54d0f5454de88d6fce60babf07c892c27d6f9dc5c5f28c73ae6e2
- **Official website**: https://mxdown.cc/

---

## v1.0.2 (build 4) — 2026-12-02

**Requirements**: Android 7.0+ (`arm64-v8a` / `x86_64`) · **Zero ads, zero tracking, zero broad storage permissions.**

### What's New
- Added full **Spanish (`es`)**, **Brazilian Portuguese (`pt`)**, and **Indonesian (`id`)** UI translations (438 strings & 11 plural rules each) alongside English and Chinese
- Updated Android 13+ per-app language selector (`locales_config.xml`) to offer English, Chinese, Spanish, Portuguese, and Indonesian

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `82.7 MB` (`86,696,189` bytes)
- **APK SHA-256**: `ba7db0cc5cb07c91fe6ea62373afc4d98bf02d17d8335219d5dafe9df2ab1fea`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/ba7db0cc5cb07c91fe6ea62373afc4d98bf02d17d8335219d5dafe9df2ab1fea
- **Official website**: https://mxdown.cc/

---

## v1.0.1 (build 3) — 2026-11-17

**Requirements**: Android 7.0+ (`arm64-v8a` / `x86_64`) · **Zero ads, zero tracking, zero broad storage permissions.**

### Highlights
- Local `yt-dlp` + isolated Android JS sandbox for YouTube (144p–4K 2160p 60fps, Shorts & 1080p+ HDR) with automatic audio+video MP4 merging
- Inline per-post download buttons for X (Twitter), Instagram, TikTok, Facebook, Reddit (with audio & original galleries), Bluesky, Threads, Pinterest, Snapchat, Tumblr, and more
- Universal MP4 header probing, HLS (`.m3u8` + AES-128) & DASH (`.mpd`) downloading, and lossless FFmpegKit MP4 remuxing
- Built-in Media3 offline player with background/lock-screen playback, speed control (0.75x–2x), and `.m4a` audio extraction

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `82.6 MB` (`86,625,165` bytes)
- **APK SHA-256**: `878597c26bec183e8443271c8873b0e3c9ad8c73bace405b794dbd6ad0d36172`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/878597c26bec183e8443271c8873b0e3c9ad8c73bace405b794dbd6ad0d36172
- **Official website**: https://mxdown.cc/
