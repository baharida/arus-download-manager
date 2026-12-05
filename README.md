<p align="center">
  <img src="assets/banner.png" alt="Arus! Download Manager" width="100%" />
</p>

<p align="center">
  <a href="https://github.com/baharida/arus-download-manager/releases/latest"><img src="https://img.shields.io/github/v/release/baharida/arus-download-manager?style=flat-square&color=13795B&label=Latest%20Release" alt="Latest Release" /></a>
  <img src="https://img.shields.io/badge/Engine-100%25%20Native%20Rust-DEA584?style=flat-square&logo=rust&logoColor=black" alt="100% Native Rust" />
  <img src="https://img.shields.io/badge/Platform-Windows%2010%20%2F%2011%20(x64)-0F6E52?style=flat-square" alt="Windows 10/11 x64" />
  <img src="https://img.shields.io/badge/Installer-Full%20Offline-178766?style=flat-square" alt="Full Offline Installer" />
  <a href="https://chromewebstore.google.com/detail/mdidagnhjbilkgbafhchnghoflbakfmk"><img src="https://img.shields.io/badge/Chrome%20Web%20Store-Manifest%20V3-1E6B52?style=flat-square" alt="Chrome Web Store Extension" /></a>
  <a href="https://addons.mozilla.org/firefox/addon/arus-download-manager/"><img src="https://img.shields.io/badge/Firefox%20Add--ons-Manifest%20V3-FF7139?style=flat-square" alt="Firefox Add-ons Extension" /></a>
  <a href="https://github.com/baharida/arus-download-manager/releases/latest"><img src="https://img.shields.io/github/downloads/baharida/arus-download-manager/total?style=flat-square&color=0D9488&label=Downloads" alt="Total Downloads" /></a>
</p>

<p align="center">
  <strong>Arus! Download Manager</strong> is a fast, lightweight, <strong>100% native Rust</strong> download manager and offline creator suite designed to blend seamlessly into <strong>Windows 10 &amp; 11</strong>. It combines 16-connection HTTP/2 acceleration, native cloud decryption, a 65+ platform video, Story &amp; live-stream downloader, offline target-size compression &amp; PDF tools, two-way local Wi-Fi QR transfers (<code>PC ⇄ Phone</code>), bundled 7-Zip archive extraction, selective BitTorrent/Magnet support, and official <strong>Chrome</strong> &amp; <strong>Firefox</strong> extensions — all with a <code>~5.6 MB</code> core updater and <code>~10 MB</code> System Tray RAM footprint.
</p>

<p align="center">
  <a href="https://github.com/baharida/arus-download-manager/releases/latest"><img src="https://img.shields.io/badge/Download%20for%20Windows%20(x64)-13795B?style=for-the-badge" height="38" alt="Download Arus! for Windows (64-bit)" /></a>&nbsp;&nbsp;<a href="https://chromewebstore.google.com/detail/mdidagnhjbilkgbafhchnghoflbakfmk"><img src="https://img.shields.io/badge/Chrome%20%2F%20Edge%20%2F%20Brave-242C38?style=for-the-badge" height="38" alt="Chrome Web Store Extension" /></a>&nbsp;&nbsp;<a href="https://addons.mozilla.org/firefox/addon/arus-download-manager/"><img src="https://img.shields.io/badge/Firefox%20%2F%20Zen%20%2F%20Floorp-FF7139?style=for-the-badge" height="38" alt="Mozilla Firefox Add-ons Extension" /></a>
</p>

---

## Native Windows 11 Fluent Interface

Rebuilt from the ground up in **Rust + Tauri v2** with zero `.NET` or Electron runtime bloat. Features **Emerald-Jade Light & Dark** themes, standalone **Floating Download Progress & Completion Windows**, **Collapsible Carousel/Batch Groups**, automatic **Date Grouping** (*Today*, *Yesterday*), **Multiple Scheduled Queues**, plain-language error diagnostics with 1-click recovery actions, full **English & Indonesian** localization synced automatically with your browser extension, and an illustrated **Feature Guide (`F1`)**.

### Light Mode
<p align="center">
  <img src="assets/preview-light.png" alt="Arus! Download Manager - Windows 11 Fluent Light Mode" width="100%" />
</p>

### Dark Mode
<p align="center">
  <img src="assets/preview-dark.png" alt="Arus! Download Manager - Windows 11 Fluent Dark Mode" width="100%" />
</p>

---

## Why Switch to Arus! 3.x?

| Metric / Capability | Legacy Heavy Managers | Arus! 3.x (Native Rust + Tauri v2) |
|---|---|---|
| **Core Patch / Update Size** | `80 – 140 MB` runtime bundles | **`~5.6 MB`** (`SHA-256` verified fast patch) |
| **System Tray Idle RAM** | `90 – 250 MB` background resident | **`~8 – 12 MB`** (WebView destroyed cleanly when minimized to tray) |
| **Cold Startup Time** | Noticeable framework warm-up | **Instant** native x86_64 machine code |
| **Browser Capture Reliability** | Cancels browser download before probing (loses auth files) | **Zero-Loss Handshake (`capture_v2`)** — pauses first; `401/403` stays safely in browser |
| **Built-in Post-Processing** | External tools or online converters required | **100% Offline** Target-MB Compressor, Image-to-PDF, FFmpeg Converter & Bundled **7-Zip** |

---

## Key Capabilities

### 1. Native Rust Download Engine, Multi-Queue & Cloud Decryption

| Capability | Description |
|---|---|
| **Dynamic 16-Connection Acceleration** | Splits HTTP/HTTPS transfers into up to 16 parallel connections with *dynamic work-stealing* (early-finishing connections automatically bisect the largest remaining chunk) and a live 16-connection progress bar that auto-hides once finished. |
| **Multi-Mirror & Crash-Safe Resume** | Pulls large files across multiple backup servers with `Content-Range` verification, automatic per-segment failover, up to `12×` smart backoff retries, OS `FlushFileBuffers` persistence, and `64 KB` tail verification after power or Wi-Fi drops. |
| **Native MEGA.nz & 15+ Cloud Resolvers** | Pure-Rust multi-segment `AES-128-CTR` decryption for public **MEGA.nz** files and folders, plus automatic direct-binary resolution (and server filename adoption) for **Google Drive** (>100 MB virus-warning bypass), **MediaFire**, **OneDrive (`1drv.ms`)**, **WeTransfer**, **Dropbox**, **Pixeldrain**, **GoFile**, **Buzzheavier**, **KrakenFiles**, **Workupload**, **Internet Archive**, **Hugging Face**, **GitHub Releases**, **SourceForge**, **Wikimedia**, and **arXiv**. |
| **Expired Link Refresh & Site Logins** | Recover stalled `HTTP 403 / 410` signed links without losing byte progress, and store host-matched **HTTP Basic Site Logins** encrypted at rest via Windows DPAPI. |
| **Multiple Queues, Bandwidth Saver & Power Actions** | Organize downloads across custom queues (*Main*, *Night Queue*, etc.) with independent concurrency & start/stop schedules, combine **Global Bandwidth Saver** with **Per-Download Speed Caps** in real time, and arm one-shot **Sleep / Hibernate / Shut Down** when all downloads finish (with a cancelable 60s countdown). |
| **Selective BitTorrent & Magnet (`Ctrl+T`)** | Pure-Rust Bencode `.torrent` & live `magnet:?` metadata fetcher (`bt-metadata-only` cached locally) paired with a self-healing `aria2c` daemon for **per-file selection before downloading**, live peer/seed counts, and configurable upload/seed ratios. |

### 2. 65+ Video Platforms, Collapsible Carousels, Live Recorder & Offline Creator Suite

| Capability | Description |
|---|---|
| **65+ Video Sites with `aria2c` Acceleration** | Download up to 4K/8K H.264 MP4 videos, playlists, **YouTube Chapters**, manual & **auto-generated subtitles**, exact time-range clips, and `320 kbps` MP3s (with embedded album cover) from **YouTube**, **TikTok**, **Instagram**, **X/Twitter**, **Facebook**, **Twitch**, **Kick**, **Bilibili**, **Vimeo**, **Reddit**, **Pinterest**, **SoundCloud**, and dozens more — accelerated over up to **8 parallel `aria2c` connections**. |
| **6-Platform Story & Collapsible Carousel Groups** | Extract Stories, Highlights, and multi-slide photo/video Carousels from **Instagram**, **TikTok (`/photo/`)**, **Facebook**, **X**, **Threads**, and **Pinterest** — neatly grouped into **single collapsible batch rows** in your download list. |
| **Lossless Live Stream Recorder (`🔴 LIVE → MP4`)** | Capture ongoing live broadcasts into crash-resistant MPEG-TS streams; click **Pause / Save MP4** anytime to losslessly remux the broadcast into a clean faststart `.mp4`. |
| **Offline Target-Size Compressor (`MB`)** | Shrink completed images, scanned PDFs, videos, or audio under strict portal limits (`0.5 MB`, `2 MB`, `5 MB`, `8 MB`, `16 MB`, or custom MB) **100% offline** with live progress — featuring corrective ABR video passes and a smart **Text-PDF Guard** that protects searchable font PDFs from rasterization. |
| **Image-to-PDF & `< 1s` Lossless Media Converter** | Combine multiple images or slides into a single aspect-ratio-preserving `.pdf`, transcode clips to **Editor-Ready H.264** (*Premiere Pro / DaVinci Resolve / CapCut*), **WhatsApp MP4**, **MP3 320 kbps**, **Animated GIF**, or mux `.srt` / `.vtt` soft subtitles in under a second. |

### 3. Two-Way Wi-Fi QR, Bundled 7-Zip Vault & Native Windows Ergonomics

| Capability | Description |
|---|---|
| **Two-Way Wi-Fi QR (`PC ⇄ Phone`)** | Share completed files (`PC → Phone` with HTTP 206 resume) or stream original 4K videos & photos (`Phone → PC`, up to `8 GB` per file) by scanning a vector QR code over local Wi-Fi/Hotspot — complete with a live **Transfer Board** showing per-device speed and progress, **zero mobile data, and zero phone apps required**. |
| **Bundled 7-Zip & Split-Archive Vault** | Ships with **7-Zip 26.06** alongside a streamed multi-part ZIP reader to extract `.zip`, `.7z`, `.rar`, `.tar.*`, and split archives (`.001`, `.part1.rar`) safely via atomic staging folders, automatic single-folder flattening, and a DPAPI-encrypted **Password Vault**. |
| **Floating Progress & Completion Windows** | Sleek standalone progress window with live speed curve, 16-connection map, and 1-click Bandwidth Saver — automatically compacting upon completion to display transfer summary (`Finished in … · avg …`) plus **Open File**, **Open Folder**, and **Copy File** buttons. |
| **Native Win32 Drag-Out, Multi-Select & Properties** | Drag completed rows directly out into WhatsApp Desktop, Telegram, Discord, Explorer, or video editors via Win32 OLE `DoDragDrop`; use `Ctrl` / `Shift` multi-selection for bulk actions, `F2` inline rename, cross-drive file moving, and `< 1 ms` **64-bit NTFS File ID** moved-file relinking. |

### 4. Zero-Loss Browser Extension Bridge, Security & Integrity

| Capability | Description |
|---|---|
| **Official Chrome & Firefox Extensions (MV3)** | Available on the **[Chrome Web Store](https://chromewebstore.google.com/detail/mdidagnhjbilkgbafhchnghoflbakfmk)** (Chrome, Edge, Brave, Opera, Vivaldi) and **[Mozilla Add-ons](https://addons.mozilla.org/firefox/addon/arus-download-manager/)** (Firefox, Zen Browser, Floorp, LibreWolf) — featuring pause-first zero-loss file capture, floating video/carousel quality pills, 1-click **Grab Page** scanning, right-click overlay-piercing image extraction, per-site toggles, and automatic cookie forwarding for authenticated downloads. |
| **Windows Defender & Mark-of-the-Web** | Automatically scans downloaded executables/installers with **Windows Defender** and writes standard NTFS `Zone.Identifier` attributes. |
| **SHA-256 Verifier & Cryptographic Updater** | Built-in `SHA-256` & `MD5` hash checker, plus a two-stage in-app updater with live download progress that strictly verifies `checksums.txt` `SHA-256` hashes before launching updates. |

---

## Installation & Upgrade

1. Visit the **[Latest Release](https://github.com/baharida/arus-download-manager/releases/latest)** page.
2. Choose your package:
   - **Fresh Install (New PCs):** Download **`Arus-Setup-x.y.z.exe`** (*~57 MB Full Offline Installer* — bundles native `Arus.exe`, `yt-dlp`, `ffmpeg`, `aria2c`, `7-Zip`, and browser extension assets; zero `.NET` runtime needed).
   - **Fast Upgrade (Existing Users):** Update directly from **Settings → Check for Updates** or run **`Arus-Update-x.y.z.exe`** (*~5.6 MB Fast Patch* — updates Arus! in seconds while keeping all downloads, queues, and settings intact).
3. Install the official companion browser extension:
   - **Google Chrome, Microsoft Edge, Brave, Opera, Vivaldi:** **[Chrome Web Store](https://chromewebstore.google.com/detail/mdidagnhjbilkgbafhchnghoflbakfmk)**
   - **Mozilla Firefox, Zen Browser, Floorp, Waterfox, LibreWolf:** **[Mozilla Firefox Add-ons](https://addons.mozilla.org/firefox/addon/arus-download-manager/)**

> **Windows SmartScreen Note:** If Windows displays *"Windows protected your PC"* when launching the installer, click **More info** → **Run anyway**. This standard notice appears for independently published freeware distributed without a paid Extended Validation (EV) certificate. Every release includes **`checksums.txt`** (`SHA-256`) so you can verify binary authenticity.

---

## Architecture & Privacy

- **Strict Loopback Security:** Desktop-to-browser communication runs exclusively on `127.0.0.1` (`:17420`), enforcing extension origin validation, anti-DNS-rebinding `Host` checks, and stripping session cookies immediately once transfers complete.
- **Zero Telemetry & Zero Ads:** 100% local execution — no analytics, no download tracking, no cloud relays, and no advertisements.
- **Windows DPAPI Encryption:** Proxy credentials, site logins, and saved archive passwords are encrypted at rest using the *Windows Data Protection API* bound to your Windows user account.

---

## Support the Project

**Arus! Download Manager** is independently crafted and completely **free — no ads, no subscriptions, and no feature paywalls**. If Arus! saves you time every day, your support helps keep development and maintenance going strong:

<p align="center">
  <a href="https://ko-fi.com/baharida"><img src="https://img.shields.io/badge/Ko--fi-Support%20on%20Ko--fi-FF5E5B?style=for-the-badge&logo=kofi&logoColor=white" height="36" alt="Support on Ko-fi" /></a>&nbsp;&nbsp;<a href="https://saweria.co/baharida"><img src="https://img.shields.io/badge/Saweria-QRIS%20(Indonesia)-D97706?style=for-the-badge" height="36" alt="Support via Saweria (Indonesia QRIS)" /></a>
</p>
