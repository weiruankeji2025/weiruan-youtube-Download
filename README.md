# 威软 YouTube 视频下载工具

[![GitHub stars](https://img.shields.io/github/stars/weiruankeji2025/weiruan-youtube-Download)](https://github.com/weiruankeji2025/weiruan-youtube-Download)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
[![官网](https://img.shields.io/badge/官网-weiruan.org-blue)](https://weiruan.org)
[![Version](https://img.shields.io/badge/version-1.0.0-6366f1?style=flat-square)](https://github.com/weiruankeji2025/weiruan-youtube-Download)
[![Platform](https://img.shields.io/badge/platform-Chrome%20%7C%20Tampermonkey%20%7C%20Windows-8b5cf6?style=flat-square)](https://github.com/weiruankeji2025/weiruan-youtube-Download)

> **版本说明**：本仓库为多版本工具集，包含 Chrome 扩展、油猴脚本与基于 yt-dlp 的 Windows 桌面版三套实现；只想装一个轻量油猴脚本的用户，请看 [youtube-downloader-userscript](https://github.com/weiruankeji2025/youtube-downloader-userscript)。

高清 YouTube 视频下载 · 自由选择分辨率 · 字幕下载 · 低内存占用 · Windows 桌面版。

## 功能亮点

- **自由选择分辨率** — 支持 360p / 480p / 720p / 1080p / 1440p / 4K / 8K 等全部可用分辨率
- **字幕下载** — 支持 SRT 和 VTT 格式字幕（含自动生成字幕与人工字幕）
- **音频提取** — 独立下载音频轨道，支持多种码率选择
- **高端 UI 设计** — 暗色主题 + 毛玻璃效果 + 渐变配色
- **低内存占用** — 纯原生 JavaScript 实现，无第三方依赖
- **三版本发布** — 油猴脚本、Chrome 扩展、Windows 桌面应用三种使用方式

项目结构：`tampermonkey/`（油猴脚本版）、`chrome-extension/`（Manifest V3 扩展版）、`desktop-app/`（pywebview + yt-dlp 桌面版，含 `main.py`、`ytdl_engine.py`、构建/启动脚本）。

## 安装 / 使用

### 方式一：油猴脚本（Tampermonkey）

1. 安装 [Tampermonkey](https://www.tampermonkey.net/) 浏览器扩展
2. 点击 Tampermonkey 图标 → 添加新脚本
3. 将 `tampermonkey/weiruan-youtube-downloader.user.js` 的全部内容复制粘贴进去并保存（Ctrl+S）
4. 打开任意 YouTube 视频页面，右下角出现下载按钮即安装成功

使用：点击右下角紫色下载按钮打开面板，在「视频下载」标签选择分辨率和格式，「音频下载」标签选择音频码率，「字幕下载」标签选择语言并点击 SRT 或 VTT。

### 方式二：Chrome 扩展

1. 打开 Chrome，地址栏输入 `chrome://extensions/`
2. 开启右上角「开发者模式」
3. 点击「加载已解压的扩展程序」，选择项目中的 `chrome-extension` 文件夹
4. 打开任意 YouTube 视频页面，点击工具栏的威软下载图标，在弹出面板中选择视频/音频/字幕下载

### 方式三：Windows 桌面应用

环境要求：Python 3.10+、Windows 10/11（WebView2 渲染引擎）、FFmpeg（推荐，用于合并视频+音频）。

```bash
cd desktop-app
pip install -r requirements.txt
python main.py
# 打包为 EXE：build.bat（输出到 dist/威软YouTube下载工具/）
```

使用：粘贴 YouTube 链接点击「解析」；「快速下载」标签一键下载预设画质（4K / 2K / 1080p 等）；「视频」「音频」「字幕」标签自由选择格式；点击底部文件夹图标可更改下载目录。桌面版技术栈：pywebview、yt-dlp、PyInstaller。

### 技术实现

- 数据获取：从 `ytInitialPlayerResponse` 提取视频数据，失败时通过 YouTube InnerTube API 回退
- 格式解析：`streamingData.formats`（混合流）与 `adaptiveFormats`（自适应独立流），含分辨率、编码器、帧率、文件大小
- 字幕处理：从 `captions.playerCaptionsTracklistRenderer` 提取字幕轨道，支持 VTT 直接下载与 SRV3 → SRT 转换
- 性能：纯原生 JavaScript 零依赖、数据缓存、SPA 导航检测、最小化 DOM 操作

### 注意事项

- 本工具仅供个人学习研究使用，请遵守 YouTube 服务条款和相关法律法规，下载内容版权归原作者所有
- 部分受保护视频可能无法获取下载链接
- 高分辨率「仅视频」格式不含音轨，需要 FFmpeg 等工具合并音视频

## 相关项目

- [威软工具箱（全部工具）](https://weiruan.org/index.php/tools/)
- [youtube-downloader-userscript](https://github.com/weiruankeji2025/youtube-downloader-userscript) — 轻量油猴版 YouTube 下载脚本
- [weiruan-music-download](https://github.com/weiruankeji2025/weiruan-music-download) — 全网音乐下载油猴脚本

## License

[MIT](LICENSE)
