<div align="center">

<img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icon.svg" width="112" alt="Tuneget icon">

# Tuneget

**Download from YouTube and Spotify — video, audio, playlists and albums, with a real preview before anything is fetched.**

[![Latest release](https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/badges/latest-release.svg)](https://github.com/BN-Nasser/TunegetPlus-releases/releases/latest) [![Downloads](https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/badges/downloads.svg)](https://github.com/BN-Nasser/TunegetPlus-releases/releases)

[**<img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/download.svg" width="18" height="18" alt=""> Download the latest release**](https://github.com/BN-Nasser/TunegetPlus-releases/releases/latest) · [<img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/globe.svg" width="18" height="18" alt=""> **Website / downloads**](https://github.com/BN-Nasser/TunegetPlus-releases/releases/latest) · [**<img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/package.svg" width="18" height="18" alt=""> All releases**](https://github.com/BN-Nasser/TunegetPlus-releases/releases)

</div>

---

## Screenshots

<img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/screenshots/download-active.png" width="860" alt="Tuneget downloading a video with live progress, speed and ETA">

| Preview | Library |
|---|---|
| ![Preview](https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/screenshots/preview_dark.png) | ![Library](https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/screenshots/library_dark.png) |

<img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/screenshots/subtitles-chapters-active.png" width="860" alt="Subtitles and chapters tab adding subtitles and chapter names to an existing video">

<img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/screenshots/settings_dark.png" width="860" alt="Settings">

## Download

| Platform | Get it |
|---|---|
| <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/linux.svg" width="18" height="18" alt=""> **Linux — desktop / CLI** | [latest release](https://github.com/BN-Nasser/TunegetPlus-releases/releases/latest) (`.deb`, Snap and standalone binaries) |
| <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/windows.svg" width="18" height="18" alt=""> **Windows — desktop / CLI** | [latest release](https://github.com/BN-Nasser/TunegetPlus-releases/releases/latest) (`.exe`) |
| <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/android.svg" width="18" height="18" alt=""> **Android** | [latest release](https://github.com/BN-Nasser/TunegetPlus-releases/releases/latest) (APK) |

### Linux — Snap / APT / terminal

```bash
sudo snap install tuneget
sudo add-apt-repository ppa:bn-nasser/apps && sudo apt update && sudo apt install tuneget
tuneget --help
```

## What's inside

- <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/play.svg" width="18" height="18" alt=""> **YouTube & Spotify** — paste a video, playlist, album or track link.
- <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/eye.svg" width="18" height="18" alt=""> **Preview first** — thumbnails, formats and subtitles shown exactly as they will be fetched, before you commit.
- <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/music.svg" width="18" height="18" alt=""> **Video or audio only** — pick quality per download.
- <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/queue.svg" width="18" height="18" alt=""> **Queue** — add several links at once and let them run.
- <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/library.svg" width="18" height="18" alt=""> **Library** — everything you downloaded, organised in one place.
- <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/terminal.svg" width="18" height="18" alt=""> **CLI included** — the same engine from your terminal (`tuneget` / `tg`).
- <img src="https://raw.githubusercontent.com/BN-Nasser/TunegetPlus-releases/main/docs/icons/moon.svg" width="18" height="18" alt=""> **Dark & light themes** — a calm interface that stays out of the way.

## Tuneget 1.7.18 — what's inside

<!-- storefront:features:start -->
- **Video up to 4K, preview first** — Paste one link or several. Every video and playlist previews with its real thumbnail, title, channel and duration; pick items with checkboxes, select all/none or a range like 1-10, choose best quality down to 240p or an exact format (resolution, fps, codec, size), and video and audio merge automatically.
- **Subtitles & chapters tab** — Already have the video? A dedicated tab walks you through four numbered steps: paste the YouTube link, choose your existing file, pick subtitles and/or chapters & names with glowing toggles, then Add — without downloading the video again. Only the missing chapter divisions or names are fetched; a file that is already complete is left untouched.
- **Subtitle languages as premium cards** — Fetch options lists the subtitle languages a video actually has as cards — original captions kept separate from auto-generated ones, with search and filtering. Your choices are saved for next time. On the Download tab subtitles are off by default and opt-in; chapters and their names are on by default.
- **Chapters inside the file** — YouTube chapters and their names embed into the downloaded video by default, so your player shows the section bar and names. Split into one file per chapter, do both, or turn chapters off — embedded, split, both or off, on desktop, mobile and terminal.
- **Collapsible playlists, honest queue** — A playlist is one group in the queue: cover, done-of-total and overall progress while folded; expand for every video's thumbnail, progress, speed and ETA. Pause, resume, cancel, retry, schedule for later, speed limit and concurrent fragments — and the queue survives restarts. Whole-job progress never jumps backwards when the audio stream starts.
- **Audio your way** — MP3, M4A or Opus up to 320 kbps, with cover art, tags and chapter markers embedded. Perfect for music, lectures and podcasts.
- **Spotify tracks, albums & playlists** — A dedicated Spotify tab, never mixed with YouTube: choose the base folder once and every playlist downloads into its own folder named after it — rename it any time, even mid-download. Tracks, albums and public playlists via spotdl; Spotify links route to the tab automatically.
- **Instant start, calm under rate limits** — The app opens instantly while library and dependency updates run in the background in parallel — never blocking the window or a running download. YouTube 429 rate-limit answers are handled with fewer requests and patient subtitle retries instead of failures.
- **Native Rust core, Python fallback** — A std-only Rust engine (zero crates, ~450 KB) scans the whole device for existing library copies in parallel and handles batch name cleanup, link splitting and SHA-256. It is an accelerator, never a dependency: without it, the identical Python implementation runs and every feature works.
- **Small app, nothing heavy bundled** — ffmpeg, yt-dlp, spotdl and rich are not bundled. If your system already has current copies, Tuneget reuses them instead of installing twice; missing ones install once for your user, with consent, checksum-verified, and update automatically in the background.
- **SponsorBlock, trim & templates** — Remove or mark sponsor segments, trim a section (01:30-04:00), use filename templates and presets, set a proxy, import browser cookies for bot checks, drag-and-drop links, clipboard link detection, completion notifications, and Jellyfin/Plex library refresh.
- **Search, subscriptions & library** — Search YouTube inside the app, import a list of links, follow a channel and get its new videos, browse everything you downloaded in the library (missing files flagged), and check the health page or run the built-in self test.
- **6 premium themes** — Graphite, Paper, Midnight, Forest, Plum and Sand — plus your own accent color. The whole app recolors instantly, with tabbed Settings (Appearance, Dependencies, Health, Advanced) and keyboard shortcuts (Ctrl+Enter previews, Alt+1-6 switches tabs).
- **Updates that ask first** — Tuneget checks for app updates on a schedule you choose and notifies you — in-app and on your desktop — when one is ready. Update now downloads inside the app with progress and cancel; nothing installs behind your back. Snap refreshes itself; Android hands the APK to the system installer.
- **Full terminal: tg** — The same engine from your terminal on Linux and Windows: smart picker with quality and sizes, premium dashboard, playlist range selection, search --pick, library, queue, retry, doctor and deps. Already have a file? Tuneget says so, with its path — no silent duplicates.
- **Private by design** — Everything runs on your device. No account, no tracking, no uploads — your links never leave your computer or phone. Download only content you have the right to download.
<!-- storefront:features:end -->

## About this repository

This repository holds the public download files for Tuneget. The source code
lives in a private repository.

<img src="https://bn-space.vercel.app/api/hit?site=tuneget-releases&pixel=1" width="1" height="1" alt="">
