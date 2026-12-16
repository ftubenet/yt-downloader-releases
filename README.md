# YT Downloader — Official Public Releases

Fast, portable Windows desktop **YouTube Downloader** built with Rust, Tauri v2, bundled `yt-dlp`, and In-App YouTube WebView Sign-In.

- **Official Landing Page, Guide & SHA-256 Verifier:** https://yt-dl-c3ec1.web.app
- **Direct Latest Download (Windows x64 Portable):** https://github.com/ftubenet/yt-downloader-releases/releases/latest/download/YT-Downloader.exe
- **All Releases:** https://github.com/ftubenet/yt-downloader-releases/releases

---

## အသုံးပြုနည်း (How to Use — Google Login & Cookies)

### 1. App ဖွင့်ခြင်း
1. `YT-Downloader.exe` ကို ဒေါင်းလုဒ်ဆွဲပြီး Double-click နှိပ်ဖွင့်ပါ (Portable — Install မလိုပါ)။
2. Windows SmartScreen ပေါ်လာပါက **More info → Run anyway** နှိပ်ပါ။
3. Header တွင် `ffmpeg` သို့ `deno` အနီရောင်ဖြစ်နေပါက **Setup Tools** ခလုတ်ကို တစ်ချက်နှိပ်ပါ (အလိုအလျောက် သွင်းပေးပါမည်)။

### 2. Google / YouTube Login ဝင်နည်း နှင့် Cookies ထည့်နည်း

#### ★ နည်းလမ်း (၁) — In-App YouTube Login (အလွယ်ဆုံး · အကြံပြုသည်)
1. App → **Cookies** Tab → **YouTube Login** → **Sign in with YouTube** ခလုတ်ကို နှိပ်ပါ။
2. ပွင့်လာသော Popup Window တွင် Google / YouTube အကောင့် ပုံမှန် Login ဝင်ပါ။
3. Login အောင်မြင်သည်နှင့် App က `/robots.txt` သို့ အလိုအလျောက်သွားပြီး Cookies သိမ်းကာ Popup ပိတ်သွားပါမည် (အစိမ်းရောင် **`Cookies: YouTube ✓`** ပြပါမည်)။
   - *Tip:* တခြား browser တွင် တစ်ချိန်တည်း မသုံးနေသော Spare Gmail Account ဖြင့် ဝင်သုံးပါက Cookie Rotate မဖြစ်ဘဲ ကြာရှည်ခံပါသည်။ Cookie expired ဖြစ်ပါက **Sign Out** → **Sign in with YouTube** ပြန်ဝင်ပါ။

#### နည်းလမ်း (၂) — Manual Paste (`cookies.txt`)
1. Browser တွင် **Private / Incognito Window** ဖွင့် → YouTube Login ဝင် → `https://www.youtube.com/robots.txt` သို့ သွားပါ။
2. *Get cookies.txt LOCALLY* extension ဖြင့် **Netscape format** (`# Netscape HTTP Cookie File`) ကို Export / Copy ယူပြီး **Private Window ကို ချက်ချင်းပိတ်ပါ**။
3. App → **Cookies** → **Manual Paste** → **Paste Clipboard** နှိပ်ပါ။

#### နည်းလမ်း (၃) — `cookies.txt` File / Browser / Off
- ရှိပြီးသား Netscape `cookies.txt` ဖိုင်ကို **Browse** ရွေးထည့်နိုင်သည် (သို့) Public ဗီဒီယိုများအတွက် **Off** ထားသုံးနိုင်သည်။

### 3. ဒေါင်းလုဒ်ဆွဲနည်း
- Single Video, **Playlist**, သို့မဟုတ် **@Channel/shorts** လင့်ခ်ကို Paste ထည့်ပါ → Thumbnail + Row စာရင်း အလိုအလျောက် ပေါ်လာမည် → **Select All** သို့ စိတ်ကြိုက်ရွေး → Quality (`Best Available`, `4K`, `1080p`, `MP3`) & Save Folder ရွေးပြီး **Download** နှိပ်ပါ။
- YouTube update ကြောင့် error တက်ပါက Header မှ **`yt-dlp ↻`** ခလုတ်ကို တစ်ချက်နှိပ်ပြီး self-update လုပ်နိုင်ပါသည်။

---

## Latest Release: `v1.0.0`

| Property | Value |
| --- | --- |
| **File** | `YT-Downloader.exe` |
| **Platform** | Windows 10 / 11 (64-bit Portable) |
| **Bundled `yt-dlp`** | `2026.12.12` |
| **File Size** | `34.31 MB (35,978,240 bytes)` |
| **Build Timestamp (MMT)** | `2026-12-16 11:29:18 PM MMT (UTC+6:30)` |
| **Build Timestamp (UTC)** | `2026-12-16 16:59:18 UTC` |
| **SHA-256** | `ACF01E173B310C8D0848F6C0752A49F900BB110D7F57D47C927C1602226BD5B0` |
| **SHA-1** | `E6539ABA62CD6AEF12E2BB088DF995EED3F8D3EA` |
| **MD5** | `2422127E120EDDA6BC283C86085CC778` |

Verify checksum in PowerShell:
```powershell
Get-FileHash .\YT-Downloader.exe -Algorithm SHA256
```

> This repository hosts **public release binaries and checksums only**. Source code is maintained privately.