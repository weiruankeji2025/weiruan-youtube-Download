> 🌐 [中文](README.md) | **English**

# WeiRuan YouTube Video Downloader

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-youtube-Download)](https://github.com/weiruankeji2025/weiruan-youtube-Download)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![Website](https://img.shields.io/badge/Website-weiruan.org-blue)](https://weiruan.org/index.php/projects/?utm_source=github&utm_medium=readme&utm_campaign=weiruan-youtube-download)
[![Version](https://img.shields.io/badge/version-1.0.0-6366f1?style=flat-square)](https://github.com/weiruankeji2025/weiruan-youtube-Download)
[![Platform](https://img.shields.io/badge/platform-Chrome%20%7C%20Tampermonkey%20%7C%20Windows-8b5cf6?style=flat-square)](https://github.com/weiruankeji2025/weiruan-youtube-Download)

> **Which version?** This repo bundles three implementations — a Tampermonkey userscript, a Chrome extension, and a Windows desktop app based on yt-dlp. If you only want a lightweight userscript, see [youtube-downloader-userscript](https://github.com/weiruankeji2025/youtube-downloader-userscript) instead.

Download YouTube videos in the resolution you choose, grab subtitles, or extract audio only.

## Features

- **Free choice of resolution** — 360p / 480p / 720p / 1080p / 1440p / 4K / 8K, whatever the video offers
- **Subtitles** — SRT and VTT, both manual and auto-generated captions
- **Audio extraction** — download the audio track alone, multiple bitrates
- **Dark glassmorphism UI**, low memory footprint, vanilla JavaScript with no third-party dependencies (browser versions)
- **Three ways to run it** — userscript, Chrome extension, Windows desktop app

Project layout: `tampermonkey/` (userscript), `chrome-extension/` (Manifest V3), `desktop-app/` (pywebview + yt-dlp, incl. `main.py`, `ytdl_engine.py`, build/launch scripts).

## Install / usage

### Option 1: Tampermonkey userscript

1. Install the [Tampermonkey](https://www.tampermonkey.net/) browser extension
2. Click the Tampermonkey icon → "Add a new script"
3. Paste the full contents of `tampermonkey/weiruan-youtube-downloader.user.js` and save (Ctrl+S)
4. Open any YouTube video page — a download button appears at the bottom right

Click the purple button to open the panel: pick resolution/format under "Video", bitrate under "Audio", or language + SRT/VTT under "Subtitles".

### Option 2: Chrome extension

1. Open `chrome://extensions/`
2. Enable "Developer mode" (top right)
3. Click "Load unpacked" and select the `chrome-extension` folder
4. Open a YouTube video and click the WeiRuan icon in the toolbar

### Option 3: Windows desktop app

Requirements: Python 3.10+, Windows 10/11 (WebView2), FFmpeg recommended (merging video + audio).

```bash
cd desktop-app
pip install -r requirements.txt
python main.py
# build an EXE: build.bat  (output: dist/威软YouTube下载工具/)
```

Paste a YouTube link and click "Parse"; "Quick download" grabs a preset quality (4K / 2K / 1080p …); the Video/Audio/Subtitles tabs give full format choice; the folder icon changes the download directory. Stack: pywebview, yt-dlp, PyInstaller.

## How it works

- Video data from `ytInitialPlayerResponse`, falling back to YouTube's InnerTube API
- Formats parsed from `streamingData.formats` (muxed) and `adaptiveFormats` (separate audio/video), with resolution, codec, frame rate and file size
- Subtitle tracks from `captions.playerCaptionsTracklistRenderer`; VTT direct download and SRV3 → SRT conversion
- Pure vanilla JS, data caching, SPA navigation detection, minimal DOM churn

## Notes

- For personal study/research only. Follow YouTube's Terms of Service and applicable law; copyright in downloaded content belongs to its owners.
- Some protected videos may not expose downloadable links.
- High-resolution "video only" formats have no audio track — merge with FFmpeg (the desktop app does this for you when FFmpeg is present).
- YouTube changes its player regularly; if a format stops resolving, check for a newer release before filing an issue.

## Related projects

- [All 70 WeiRuan open-source projects & online tools](https://weiruan.org/index.php/projects/?utm_source=github&utm_medium=readme&utm_campaign=weiruan-youtube-download)
- [VPS restock tracker (DMIT / BandwagonHost / HostDare …)](https://weiruan.org/index.php/restock/?utm_source=github&utm_medium=readme&utm_campaign=weiruan-youtube-download)
- [youtube-downloader-userscript](https://github.com/weiruankeji2025/youtube-downloader-userscript) — lightweight userscript-only version
- [weiruan-music-download](https://github.com/weiruankeji2025/weiruan-music-download) — music download userscript

## License

[MIT](LICENSE)
