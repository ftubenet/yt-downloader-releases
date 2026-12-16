# YT Downloader — Official Public Releases

Fast, portable Windows desktop **All-in-One Video Downloader** supporting **YouTube, Facebook, Instagram, TikTok, X (Twitter), Threads, Bilibili, Douyin, VK, OK.ru & 1,000+ yt-dlp sites** — built with Rust, Tauri v2, bundled `yt-dlp`, and **In-App Multi-Site Browser Login**.

- **Official Website, Supported Sites & SHA-256 Verifier:** https://yt-dl-c3ec1.web.app
- **Direct Latest Download (Windows x64 Portable):** https://github.com/ftubenet/yt-downloader-releases/releases/latest/download/YT-Downloader.exe
- **All Releases:** https://github.com/ftubenet/yt-downloader-releases/releases

---

## Supported Sites & Cookies (Browser Login ဝင်ထားရင် ပိုကောင်းပါတယ်)

| Site | What You Can Download | Cookies / Login |
| --- | --- | --- |
| **YouTube** | 4K/1080p, Shorts, Playlists, @Channels, MP3, Subtitles | 🟡 Recommended (1080p+ & Bot Check) |
| **Facebook** | Public Videos, Reels, Watch, Group/Private | 🟡 Recommended (Private & Reels) |
| **Instagram** | Reels, Posts, Carousels, Stories, Highlights | 🔴 Required (Mostly) |
| **TikTok** | No-Watermark Videos, @Profiles, Slideshows | 🟢 Optional (Login helps Profiles) |
| **X (Twitter)** | Videos, GIFs, Spaces | 🟢 Optional (18+ / Private) |
| **Threads** | Videos & Media Posts | 🟡 Recommended (Instagram session) |
| **Bilibili** | 1080p / 4K, Multi-part, Bangumi | 🟡 Recommended (Unlocks 1080p/4K) |
| **Douyin (抖音)** | Short Videos & HD Clips | 🟡 Recommended (Anti-bot bypass) |
| **VK / OK.ru** | Videos, Clips, Movies, Series, Live VODs | 🟢 Optional (Private/Restricted) |
| **Reddit, Vimeo, Twitch, SoundCloud, Pinterest, Kick, Rumble + 1,000+ more** | Videos, Clips, Audio | 🟢 Public OK (Custom Login supported) |

> **Tip:** Public ဗီဒီယိုအများစုကို Cookies မထည့်ဘဲ ဒေါင်းနိုင်သော်လည်း App ထဲမှ **In-App Browser Login** ဝင်ထားရင် ပိုကောင်းပါတယ် — 1080p/4K အမြင့်ဆုံး Quality၊ Instagram/Facebook/Douyin/Bilibili နှင့် Bot Check များ အလွယ်တကူ ကျော်နိုင်ပါသည်။ *(Netflix, Disney+, Spotify လို DRM ကာကွယ်ထားသော Paid Streaming များ မရပါ။)*

---

## Latest Release: `v1.1.0`

| Property | Value |
| --- | --- |
| **File** | `YT-Downloader.exe` |
| **Platform** | Windows 10 / 11 (64-bit Portable) |
| **Bundled `yt-dlp`** | `2026.12.12` |
| **File Size** | `34.43 MB (36,097,536 bytes)` |
| **Build Timestamp (MMT)** | `2026-12-17 01:07:14 AM MMT (UTC+6:30)` |
| **Build Timestamp (UTC)** | `2026-12-16 18:37:14 UTC` |
| **SHA-256** | `3998C4C2250F609A035B9CCBE92609F3CA621ED565A772EA763003FBD7BC0A21` |
| **SHA-1** | `CDA69545EE33A5EDAF959F1409676A0B40B7D43F` |
| **MD5** | `792B5F209E9ADDBA06427DA908F1220E` |

Verify checksum in PowerShell:
```powershell
Get-FileHash .\YT-Downloader.exe -Algorithm SHA256
```

> This repository hosts **public release binaries and checksums only**. Source code is maintained privately.