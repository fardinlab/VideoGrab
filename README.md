
<div align="center">

# 🎬 Download Social Video

**Save Videos. Watch Anytime.**

[![Version](https://img.shields.io/github/v/release/fardinlab/VideoGrab?style=for-the-badge&color=00D98B)](https://github.com/fardinlab/VideoGrab/releases/latest)
[![Android](https://img.shields.io/badge/Android-10%2B-3DDC84?style=for-the-badge&logo=android&logoColor=white)](https://github.com/fardinlab/VideoGrab/releases/latest)
[![Downloads](https://img.shields.io/github/downloads/fardinlab/VideoGrab/total?style=for-the-badge&color=00D98B)](https://github.com/fardinlab/VideoGrab/releases)
[![GitHub Stars](https://img.shields.io/github/stars/fardinlab/VideoGrab?style=for-the-badge&color=gold)](https://github.com/fardinlab/VideoGrab/stargazers)

### Developed by Fardin Sagor 🇧🇩

[![Download APK](https://img.shields.io/badge/DOWNLOAD-LATEST_APK-00D98B?style=for-the-badge&logo=android&logoColor=white)](https://github.com/fardinlab/VideoGrab/releases/latest)

</div>

---

## 📱 About

**Download Social Video** is a modern Android video downloader that allows users to save authorized videos directly to their devices.

Featuring a premium dark emerald interface, smart video preview, background downloads, a built-in video player and automatic update checks.

No separate downloader server or paid API key required.

---

## 🌐 Supported Platforms

| Platform | Support |
|---|---|
| YouTube | ✅ |
| Facebook | ✅ |
| Instagram | ✅ |
| TikTok | ✅ |
| Compatible video websites | ✅ |

Support depends on video availability and platform restrictions.

---

## ✨ Features

- No app-imposed video size limit (device storage and system limits still apply)
- Editing-friendly MP4 output with H.264/AVC video and AAC audio (when audio is present)
- Original and HD video quality
- Batch download of up to 20 links
- Smart Paste with automatic video preview
- Emerald gradient reading animation and download enabled only after a successful preview
- Video preview and estimated file size
- Live download speed
- Estimated remaining time
- Background downloading
- Download notifications
- Pause, resume and cancel controls
- Wi-Fi Only mode
- Automatic pause when Wi-Fi disconnects
- Resume when Wi-Fi returns, where supported
- Built-in video player
- Download history
- Rename downloaded videos
- Duplicate video detection
- Storage information
- Bengali and English languages
- Automatic app update checks
- In-app APK update installation with confirmation
- Premium dark green gradient UI

---

## 🔄 Media Converter (V13)

Choose **Converter** from the bottom navigation, select a local video or WebP/GIF, choose MP4, MOV, MKV, WebM, AVI, M4V, animated WebP or GIF, and tap **Convert & save**. All conversion runs on the device; the original file is unchanged.

Smart conversion copies compatible streams without changing their quality. The V13 quality fix correctly composites transparent graphics (including ProRes 4444) onto black for MP4, instead of revealing hidden RGB pixels. High quality uses H.264/AVC 8-bit for broad phone/editor compatibility and avoids intentional downscaling or frame-rate reduction; odd dimensions may be padded by one pixel. Maximum sharpness uses lossless encoding where supported and may produce larger files or reduce player compatibility. MP4 output does not preserve transparency. Compatible MOV streams, including ProRes, can be copied without re-encoding. WebP and GIF cannot store audio; GIF has a limited color palette. Static WebP becomes a one-second silent video. Animated WebP preserves frame timing where the target permits it.

Conversion progress, cancellation, completion notifications, and Open/Share are available. Files are saved in `Downloads/VideoGrab/Converted/`. Large jobs may require substantial temporary storage and memory.

## AI Detect Remove — Image Metadata Cleaner (V15)
The left Home crystal tile opens an offline image metadata utility. Choose a JPEG, PNG, or WebP (up to 24 MiB, subject to memory); cleaning starts automatically and a preview appears below with the original resolution, sizes, and removed metadata categories. Save a separate copy to `Downloads/VideoGrab/Images/`. No image is uploaded, resized, or re-encoded. Recognized EXIF, XMP, text/comments, and embedded credentials are removed from the new copy; color profiles and needed orientation information are retained. Some files have no removable metadata; unsupported or malformed containers fail without changing the original. This does not determine whether an image is AI-generated or guarantee that any AI detector or platform will stop recognizing it. Keep original credentials and accurately disclose AI edits. No camera metadata is fabricated.

## Image Converter (V14)

Touch **Image Converter** on the Home crystal display. Pick a static image or several images, a PDF, DOCX, PPTX, or TXT. Images and PDF can be converted into PNG, JPG, WebP, BMP, PDF, PPTX, or DOCX. Multipage images are saved as a ZIP; Office output contains one rendered page image per slide/page, not editable text. PDF pages render at 216 dpi (memory permitting). DOCX/PPTX/TXT can be exported to TXT or text-only PDF; original Office formatting, images and charts are not reconstructed. Password-protected PDFs, legacy Office formats, and unsupported image codecs are not supported. All conversion runs locally; files are saved in `Downloads/VideoGrab/Documents/`. Keep the converter screen open while processing. 

## 📥 Download APK

[**⬇️ Download Latest Version**](https://github.com/fardinlab/VideoGrab/releases/latest)

Choose the compatible APK from the release assets.

| Architecture | Recommended Device |
|---|---|
| ARM64 | Most modern Android phones |
| ARMv7 | Older 32-bit Android phones |
| x86_64 | Compatible emulators and devices |
| Universal | All included architectures |

**ARM64 is recommended for most modern Android users.**

---

## 📲 Installation Guide

1. Download the compatible APK.
2. Open the downloaded APK.
3. Allow installation from the download source if Android requests permission.
4. Confirm installation.
5. Open Download Social Video.
6. Allow notifications for download progress and update alerts.

---

## 🎬 How to Use

1. Copy an authorized video URL.
2. Open the application.
3. Tap Paste.
4. Select your preferred video quality.
5. Wait for the automatic preview to finish; retry if it fails.
6. Tap Download Video when it becomes available. Only download authorized content.

Downloaded videos are saved in:

`Downloads/VideoGrab/`

---

## 🇧🇩 বাংলা নির্দেশনা

- GitHub Releases থেকে APK ডাউনলোড করুন।
- অ্যাপটি ইনস্টল করুন।
- অনুমোদিত ভিডিওর লিংক কপি করে Paste করুন।
- ভিডিওর Quality নির্বাচন করে স্বয়ংক্রিয় Preview শেষ হওয়া পর্যন্ত অপেক্ষা করুন।
- Download Video বাটনে ক্লিক করুন।
- Batch Download দিয়ে একাধিক ভিডিও ডাউনলোড করুন।
- Settings থেকে বাংলা ভাষা এবং Wi-Fi Only Mode চালু করুন।

---

## 🔄 Automatic Updates

Starting with Version 1.9, the application checks the static `update.json` attached to the latest public release rather than using the GitHub REST API. Checks run on app launch and every five minutes while the app is open. Settings also has a manual update check and a link to official releases.

When an update is available, users can download the new APK directly from the app and confirm installation.

The release workflow automatically generates and publishes `update.json` with the APK sizes and SHA-256 hashes. The updater verifies the hash, package, newer version code and same application signing key before requesting Android installation confirmation.

If an older version is affected by GitHub API rate limiting, install Version 1.9 from the official release once to switch to the new updater. Network availability and Android notification/installation permissions still apply.

---

## ⚙️ System Requirements

| Requirement | Details |
|---|---|
| Operating System | Android 10 or higher |
| Internet | Wi-Fi or Mobile Data |
| Maximum Video Size | No app-imposed limit |
| Language | English and Bengali |
| Recommended Free Storage | Enough for source streams, conversion and the saved MP4 |

---

## 🔐 Privacy & Limitations

- Downloads are processed directly on the user's device.
- Download history is stored locally.
- No separate downloader hosting is required.
- Only download content you own or have permission to download.
- Private, expired, login-restricted or DRM-protected videos may not be supported.
- Facebook Story downloads are not guaranteed.
- Download size, speed and remaining time may be estimates. Preview size refers to the source; the final MP4 may be larger after conversion.
- Incompatible codecs (AV1, VP9, etc.) are converted locally to H.264/AAC MP4; compatible streams are reused when possible. Conversion can take time, and high-resolution files may exceed an editor's device-specific capabilities. Existing downloads are unchanged.
- Pause and resume availability depends on the video source.

This application is not affiliated with YouTube, Facebook, Instagram, TikTok or their respective owners.

---

## 🛠️ Technologies

- Android SDK
- Java
- Gradle
- GitHub Actions
- yt-dlp
- youtubedl-android
- FFmpeg

Third-party components are subject to their respective licenses.

---

## 🐛 Bug Reports & Suggestions

[Report an Issue](https://github.com/fardinlab/VideoGrab/issues)

Your feedback helps improve the application.

---

## 👨‍💻 Developer

**Fardin Sagor**

Bangladesh 🇧🇩

[![GitHub](https://img.shields.io/badge/GitHub-fardinlab-181717?style=for-the-badge&logo=github)](https://github.com/fardinlab)

---

<div align="center">

### 💚 Made in Bangladesh

**Download Social Video**

Developed by Fardin Sagor

⭐ Star this repository if you like this project.

</div>
