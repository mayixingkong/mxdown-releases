<p align="center">
  <img src="assets/banner.jpg" alt="MxDown — Ad-Free Android Video Downloader" width="100%">
</p>

# MxDown for Android

**100% Ad-Free Android Video Downloader — Built-in Browser (Ad Blocker & Incognito), Local `yt-dlp` & FFmpegKit, Media3 Offline Player, TV Casting & Private Vault.**

[![Official Website](https://img.shields.io/badge/Website-mxdown.cc-2a55f0?style=flat-square)](https://mxdown.cc/)
[![Latest Release](https://img.shields.io/github/v/release/mayixingkong/mxdown-releases?style=flat-square&label=Download%20APK)](https://github.com/mayixingkong/mxdown-releases/releases/latest)
[![APKPure](https://img.shields.io/badge/APKPure-Official-24cd77?style=flat-square)](https://apkpure.com/p/cc.mxdown.play.full)
[![Platform](https://img.shields.io/badge/Android-7.0%2B%20(arm64--v8a)-3ddc84?style=flat-square)](#download--verify)
[![Ads](https://img.shields.io/badge/Ads-Zero-16a34a?style=flat-square)](#privacy--security)

> **License & Distribution Note**: MxDown (`cc.mxdown.play.full`) is **closed-source freeware** — 100% free and ad-free, running locally on your device using open-source engines (`yt-dlp`, `FFmpegKit`, and `Media3`). This public repository hosts official signed APK releases, verification hashes, changelog, Obtainium update tracking, and community issue tracking.  
> [English](https://mxdown.cc/) · [繁體中文](https://mxdown.cc/zh-tw/) · [日本語](https://mxdown.cc/ja/) · [한국어](https://mxdown.cc/ko/) · [Español](https://mxdown.cc/es/) · [Português](https://mxdown.cc/pt/) · [Français](https://mxdown.cc/fr/) · [Deutsch](https://mxdown.cc/de/) · [Русский](https://mxdown.cc/ru/) · [Indonesia](https://mxdown.cc/id/) · [Tiếng Việt](https://mxdown.cc/vi/) · [ไทย](https://mxdown.cc/th/) · [हिन्दी](https://mxdown.cc/hi/) · [Türkçe](https://mxdown.cc/tr/) · [Supported Sites](https://mxdown.cc/supported-sites/) · [Tutorials](https://mxdown.cc/tutorials/) · [Changelog](CHANGELOG.md)

---

## Highlights

- **100% Ad-Free & Privacy-First** — Zero ads, no ad SDKs, no ad IDs, no accounts, and optional diagnostics opt-out in Settings.
- **YouTube up to 4K 60fps, HDR & Audio-Only** — Powered by a local `yt-dlp` engine + reused isolated Android JS sandbox (no remote conversion servers), automatic video+audio MP4 remuxing, and automatic expired-URL refresh on resume.
- **Inline Per-Post Download Buttons** — Browse naturally inside the built-in browser and tap a clean download icon right on posts across:
  - **X (Twitter)** (multi-quality MP4, multi-video posts, GIFs, `?name=orig` photos)
  - **Instagram** (Reels, posts, multi-slide carousels, Stories & Highlights)
  - **TikTok** (watermark-free videos & photo slideshows)
  - **Reddit** (always with AAC audio + full-res `i.redd.it` galleries & original GIFs)
  - **Bluesky** (HLS video with audio + full-size galleries)
  - **Threads** (multi-video, mixed carousels, replies & GIPHY stickers)
  - **Facebook** (Reels, Feed, Pages, full Story sets & Desktop HD)
  - **Pinterest, Snapchat, Tumblr, VK, Kwai, Telegram, Dailymotion, Twitch, Imgur, Streamable** & more
- **Universal Web Sniffing** — Detects direct MP4/MOV/audio, probes MP4 headers to group resolutions into one clean picker, downloads **HLS (`.m3u8`, AES-128)** & **DASH (`.mpd`)** streams, filters pre-roll ad clips, and remuxes losslessly via local **FFmpegKit** (`-c copy +faststart`).
- **Offline Player, Custom Playlists & TV Casting** — Media3 offline player with Android 12+ PiP, gestures, screen lock, external `.srt`/`.vtt` subtitles, sleep timer, drag-to-reorder playlists, **DLNA & Chromecast** TV casting, and one-tap **Extract audio (`.m4a`)**.
- **Built-in Browser, Image Preview & Private Vault** — Web ad & pop-up blocker, isolated Multi-Profile incognito tabs, 10+ search engines + custom `%s`, zoomable image/GIF/WebP previewer, biometric-locked **Private Vault** (`.nomedia` + anti-screenshot), and **15 languages** with an in-app language picker.

---

## Download & Verify

| Source | Link |
|---|---|
| Official Website (Direct CDN) | https://mxdown.cc/ |
| GitHub Releases | [Latest APK Release](https://github.com/mayixingkong/mxdown-releases/releases/latest) |
| APKPure (Official Listing) | https://apkpure.com/p/cc.mxdown.play.full |
| Obtainium (Auto-Updates) | Add `https://github.com/mayixingkong/mxdown-releases` in [Obtainium](https://obtainium.imranr.dev/) |

### Signing Certificate Verification

All official MxDown APKs are signed with the same release certificate across every update:

```text
Package ID:          cc.mxdown.play.full
Signing Cert SHA-256: 3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd
```

Every release also publishes its exact APK SHA-256 hash and a **VirusTotal** scan link in the release notes and on [mxdown.cc](https://mxdown.cc/#install).

### Why is the APK ~52 MB?

MxDown bundles a complete local **FFmpegKit** muxer and local **yt-dlp** engine directly inside the APK so 4K video+audio merging, HLS/DASH remuxing, and `.m4a` audio extraction run 100% on your device — with no remote servers and no separate plugins to install.

---

## Privacy & Security

- **Minimal Permissions**: Uses Android `MediaStore` on Android 10+ (**zero broad storage permissions**). Never requests camera, microphone, location, contacts, or SMS.
- **On-Device Data & Private Vault**: Browsing history, bookmarks, cookies, playlists, Private Vault files, and downloaded files stay strictly on your device and are excluded from Android cloud backups.
- **Optional Diagnostics**: Anonymous usage stats & crash reports can be toggled off anytime in **Settings → Usage & crash diagnostics**.

---

## Feedback & Site Requests

- Want a new site supported or found a broken extractor? [Open an Issue](https://github.com/mayixingkong/mxdown-releases/issues/new/choose) or email `mxdownapp@gmail.com`.
- Please only download content you own or are authorized to save. DRM-protected streams and ongoing live streams are not supported.
