<p align="center">
  <img src="assets/banner.jpg" alt="MxDown — Ad-Free Android Video Downloader" width="100%">
</p>

# MxDown for Android

**100% Ad-Free Android Video Downloader — Built-in Browser, Local `yt-dlp` & FFmpegKit, and Offline Media3 Player.**

[![Official Website](https://img.shields.io/badge/Website-mxdown.cc-2a55f0?style=flat-square)](https://mxdown.cc/)
[![Chinese Website](https://img.shields.io/badge/中文官网-mxdown.cc%2Fzh-2a55f0?style=flat-square)](https://mxdown.cc/zh/)
[![Latest Release](https://img.shields.io/github/v/release/mayixingkong/mxdown-releases?style=flat-square&label=Download%20APK)](https://github.com/mayixingkong/mxdown-releases/releases/latest)
[![Platform](https://img.shields.io/badge/Android-7.0%2B%20(arm64--v8a%20%7C%20x86__64)-3ddc84?style=flat-square)](#download--verify)
[![Ads](https://img.shields.io/badge/Ads%20%26%20Tracking-Zero-16a34a?style=flat-square)](#privacy--security)

> This repository hosts official signed APK releases, verification hashes, changelog, and community issue tracking for **MxDown**.  
> [English](https://mxdown.cc/) · [中文](https://mxdown.cc/zh/) · [Español](https://mxdown.cc/es/) · [Português](https://mxdown.cc/pt/) · [Bahasa Indonesia](https://mxdown.cc/id/) · [Supported Sites](https://mxdown.cc/supported-sites/) · [Changelog](CHANGELOG.md)

---

## Highlights

- **100% Ad-Free & Zero Analytics** — No ad SDKs, no popups, no promotional notifications, no accounts.
- **YouTube up to 4K 60fps & HDR** — Powered by a local `yt-dlp` engine + isolated Android JS sandbox (no remote conversion servers), automatic video+audio MP4 remuxing, and automatic expired-URL refresh on resume.
- **Inline Per-Post Download Buttons** — Browse naturally inside the built-in browser and tap a clean download icon right on posts across:
  - **X (Twitter)** (multi-quality MP4, multi-video posts, GIFs, `?name=orig` photos)
  - **Instagram** (Reels, posts, multi-slide carousels, Stories & Highlights)
  - **TikTok** (watermark-free videos & photo slideshows)
  - **Reddit** (always with AAC audio + full-res `i.redd.it` galleries & original GIFs)
  - **Bluesky** (HLS video with audio + full-size galleries)
  - **Threads** (multi-video, mixed carousels, replies & GIPHY stickers)
  - **Facebook** (Reels, Feed, Pages, full Story sets & Desktop HD)
  - **Bilibili** (1080p/4K DASH auto-merge, multi-part, Bangumi & auto URL refresh)
  - **Xiaohongshu / RedNote, Douyin & Kuaishou** (watermark-free videos & multi-photo notes)
  - **Pinterest, Snapchat, Tumblr, VK, Kwai, Telegram, Dailymotion, Twitch, Imgur, Streamable** & more
- **Universal Web Sniffing** — Detects direct MP4/MOV/audio, probes MP4 headers to group resolutions into one clean picker, downloads **HLS (`.m3u8`, AES-128)** & **DASH (`.mpd`)** streams, filters pre-roll ad clips, and remuxes losslessly via local **FFmpegKit** (`-c copy +faststart`).
- **Built-in Media3 Offline Player** — Background & lock-screen playback, 0.75x–2x speed control, playlists, and one-tap **Extract audio (`.m4a`)**.

---

## Download & Verify

| Source | Link |
|---|---|
| Official Website (Direct CDN) | https://mxdown.cc/ |
| GitHub Releases | [Latest APK Release](https://github.com/mayixingkong/mxdown-releases/releases/latest) |
| Obtainium (Auto-Updates) | Add `https://github.com/mayixingkong/mxdown-releases` in [Obtainium](https://obtainium.imranr.dev/) |

### Signing Certificate Verification

All official MxDown APKs are signed with the same release certificate across every update:

```text
Package ID:          cc.mxdown.play.full
Signing Cert SHA-256: 3c7ab2e075ee4a0e332a9a9b385877317589eed90b5f909e4e7ef1aa492a36fd
```

Every release also publishes its exact APK SHA-256 hash and a **VirusTotal** scan link in the release notes and on [mxdown.cc](https://mxdown.cc/#install).

### Why is the APK ~82 MB?

MxDown bundles a complete local **FFmpegKit** muxer and local **yt-dlp** engine directly inside the APK so 4K video+audio merging, HLS/DASH remuxing, and `.m4a` audio extraction run 100% on your device — with no remote servers and no separate plugins to install.

---

## Privacy & Security

- **Minimal Permissions**: Uses Android `MediaStore` on Android 10+ (**zero broad storage permissions**). Never requests camera, microphone, location, contacts, or SMS.
- **On-Device Data**: Browsing history, bookmarks, cookies, and downloaded files stay strictly on your device and are excluded from Android cloud backups.
- **Optional Crash Reports**: Crash reporting can be toggled off anytime in **Settings → Send crash reports**.

---

## 中文简介

**MxDown 安卓版**：一款完全免费、无广告、无需账号的原生安卓视频下载器，将**内置多标签浏览器 + 本地 yt-dlp / FFmpegKit 下载引擎 + Media3 离线播放器**合而为一。

- **支持平台**：YouTube 最高 4K 60fps / HDR、B站（1080p/4K DASH 合并、分P、番剧）、X（Twitter）、Instagram、TikTok / 抖音 / 快手无水印、小红书多图与视频、Reddit（自带声音与原图）、Bluesky、Threads、Facebook、Pinterest 及全网通用 M3U8（HLS）/ DASH / MP4 嗅探。
- **纯净克制**：零广告、零广告 SDK、零使用统计；Android 10+ 走 `MediaStore`，**不申请存储读写/相册/位置/通讯录权限**。
- **下载地址**：[中文官网](https://mxdown.cc/zh/) 或本仓库 [Releases](https://github.com/mayixingkong/mxdown-releases/releases/latest)（支持 Obtainium 订阅更新）。

---

## Feedback & Site Requests

- Want a new site supported or found a broken extractor? [Open an Issue](https://github.com/mayixingkong/mxdown-releases/issues/new/choose) or email `mxdownapp@gmail.com`.
- Please only download content you own or are authorized to save. DRM-protected streams and ongoing live streams are not supported.
