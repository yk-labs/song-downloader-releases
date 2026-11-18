# SongDownloader

A simple Windows app for families: paste a song link (or type a song name) and download it as an MP3.
Videos as MP4 and whole playlists work too. This repo has only the releases (the exe), no code.

## Download

### [⬇ Download SongDownloader.exe](https://github.com/ykrantz-labs/song-downloader-releases/releases/latest/download/SongDownloader.exe)

Always the newest version. One file, no install. Older versions and what changed: [Releases](https://github.com/ykrantz-labs/song-downloader-releases/releases).

## How to use

1. Save `SongDownloader.exe` wherever is handy (Desktop, Downloads, a OneDrive folder…) and double-click it.
   The first time, Windows may say "Windows protected your PC": click **More info > Run anyway**.
2. The app opens in your browser. The first time, it asks to download its tools (about 330 MB): click **Download** and wait.
3. Paste a link (or type a song name, click **🔍 Search** and pick the song), then click **Download**.
4. Your songs are in **Downloads\SongDownloader\Songs** (videos in **Videos**).

To update, close the app, download the new `SongDownloader.exe` and put it in place of the old one
(wherever you saved it). History and settings are kept.

### Windows blocks the app?

The app is not code-signed, so Windows can warn about it or, on some PCs, block it.

- **"Windows protected your PC" (SmartScreen):** click **More info > Run anyway**.
- **The file will not open at all (Smart App Control):** this Windows setting blocks unsigned apps. Open
  **Windows Security > App & browser control > Smart App Control settings** and choose **Off**.
  Note: once turned off, it cannot be turned on again without reinstalling Windows.

## Usage note and disclaimer

- For personal family use only. Only download content you have the right to download (your own uploads, free or Creative Commons content, or content the rights holder allows to be downloaded). Respect copyright and the terms of service of the sites you use.
- The user is responsible for what they download. This project does not host, store, or share any media.
- Not affiliated with, endorsed by, or connected to any website or service.
- Third-party tools are **not included** in the exe. The app downloads them from their official sources, and each one keeps its own license: [yt-dlp](https://github.com/yt-dlp/yt-dlp) (Unlicense), [FFmpeg](https://ffmpeg.org/legal.html) (gyan.dev builds: GPL), [Deno](https://github.com/denoland/deno) (MIT). The app only runs them as separate programs.
- Provided "as is", without any warranty.
