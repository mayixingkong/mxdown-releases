# Changelog

## v1.0.3 (build 5) — 2026-12-03

**Requirements**: Android 7.0+ (`arm64-v8a` / `x86_64`) · **Zero ads, zero tracking, zero broad storage permissions.**

### What's New
- **Upgraded bundled `yt-dlp` to `2026.11.23`** — Includes the latest YouTube player client fixes (`tv` default JS variant, temporary STS workaround, `ios_producer` client)
- **Expanded search engines + Custom search engine** — Added **YouTube**, **Yandex**, **Brave Search**, **Startpage**, **Yahoo**, **Sogou**, and **Custom (`%s` URL template)** with domain subtitles in Settings
- **Refreshed home shortcuts with bundled high-res brand icons** — Replaced legacy shortcuts with the most popular supported video/social platforms (locale-aware defaults for Chinese & global users), using crisp offline icons with zero network calls on the home screen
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
- Deep support for Bilibili (DASH merge, multi-part, Bangumi, auto URL refresh), Xiaohongshu / RedNote, Douyin & Kuaishou watermark-free links
- Universal MP4 header probing, HLS (`.m3u8` + AES-128) & DASH (`.mpd`) downloading, and lossless FFmpegKit MP4 remuxing
- Built-in Media3 offline player with background/lock-screen playback, speed control (0.75x–2x), and `.m4a` audio extraction

### Verification
- **Package ID**: `cc.mxdown.play.full`
- **File size**: `82.6 MB` (`86,625,165` bytes)
- **APK SHA-256**: `878597c26bec183e8443271c8873b0e3c9ad8c73bace405b794dbd6ad0d36172`
- **Signing Cert SHA-256**: `3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd`
- **VirusTotal**: https://www.virustotal.com/gui/file/878597c26bec183e8443271c8873b0e3c9ad8c73bace405b794dbd6ad0d36172
- **Official website**: https://mxdown.cc/
