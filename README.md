# Cloudy Pro Native — Official Signed APK Releases

[![Download Latest APK](https://img.shields.io/badge/Download-Latest%20Signed%20APK-00E5FF?style=for-the-badge&logo=android&logoColor=0A0E17)](https://github.com/Simijaat/Cloudy-Pro-Releases/releases/latest)
[![Zero-Rate-Limit OTA Feed](https://img.shields.io/badge/OTA%20Feed-latest.json-10B981?style=for-the-badge&logo=json&logoColor=white)](https://raw.githubusercontent.com/Simijaat/Cloudy-Pro-Releases/main/latest.json)
[![Platform](https://img.shields.io/badge/Platform-Android%208.0%2B%20(100%25%20Native%20Kotlin)-3B82F6?style=for-the-badge&logo=kotlin&logoColor=white)](https://github.com/Simijaat/Cloudy-Pro-Releases/releases/latest)

Official public binary distribution and over-the-air (OTA) update repository for **Cloudy Pro Native** (`com.cloudypro.nativeapp`).

- **Direct Latest Release Page:** [**Download Latest Signed APK (`Cloudy-Pro-v1.0.x.apk`)**](https://github.com/Simijaat/Cloudy-Pro-Releases/releases/latest)
- **Live OTA Metadata (`latest.json`):** [`https://raw.githubusercontent.com/Simijaat/Cloudy-Pro-Releases/main/latest.json`](https://raw.githubusercontent.com/Simijaat/Cloudy-Pro-Releases/main/latest.json)

---

## What Is Cloudy Pro Native?

**Cloudy Pro Native** is a fast, private, 100% native Android cloud vault for your photos, videos, and contacts. Instead of paying recurring monthly cloud subscriptions or handing your personal media to a shared third-party server, Cloudy Pro lets you link your own free **Cloudinary** storage nodes (`10 GB` safe storage + `15 GB` monthly export bandwidth per node) into a single, seamless, cryptographically verified personal vault.

### Key Highlights
- **Instant `0ms` Local Gallery:** Powered by an on-device Room snapshot database, 360px hardware video thumbnails, a 120fps fast-scroll date scrubber, a `Jump to Date` calendar sheet, and a Liquid Glass **Media3 (ExoPlayer)** video player.
- **Multi-Node Cloud Pooling (`10 GB` Storage / `15 GB` Monthly Export Split):** Connect one or more free Cloudinary accounts. Each node safely stores up to **10 GB** of media while reserving **15 GB** of monthly credits so you can always export your entire vault to a new phone.
- **Smart Large-File Handling:**
  - **Photos `> 10 MB`:** Automatic EXIF-safe compression to `8.0–9.2 MB` (or Skip).
  - **Videos `> 100 MB`:** Lossless keyframe splitting into `~93 MB` segments that automatically stitch back into a single bit-exact MP4 on export, 4K-aware hardware compression (`~94 MB`), or Skip.
- **Dual-Hash SHA-256 Verification (`Zero Wasted Bandwidth`):** Tracks both the original file SHA-256 and the cloud payload SHA-256. Monthly Exports automatically skip every photo or video already on your phone.
- **Contacts Vault & Account-Aware Smart Merge:** Full device contact backup (GZIP-compressed), New-Device Wipe Guard, Restore Pre-Flight summary, and 1-tap Smart Merge to clean up duplicate contacts on your phone.
- **Built-In Local Storage Insights:** Fast 2-pass SHA-256 duplicate file finder and `> 100 MB` heavy video analyzer with safe Android OS deletion.
- **Automatic In-App OTA Updates:** The app checks `latest.json` automatically after unlock, pauses any active backup/export safely before updating, verifies the downloaded APK's SHA-256 checksum, and installs in-place using a permanent release signing certificate.

---

## Latest Release Changelog

<!-- LATEST_CHANGELOG_START -->
### v1.0.26 (Build 126) — `2026-12-13T03:58:17Z`

- **Direct APK Download:** [`Cloudy-Pro-v1.0.26.apk`](https://github.com/Simijaat/Cloudy-Pro-Releases/releases/download/v1.0.26/Cloudy-Pro-v1.0.26.apk)
- **SHA-256 Checksum:** `075704ba1566ff8312cc78b38204a39d7898f60de0914d18ce20ecb15135e1b4`

**[2026-12-12] Video Player Full Screen View System Fix & Landscape Overhaul**

- **Zero-Reload Orientation & Seamless Playback (`AndroidManifest.xml`, `MainActivity.kt`):**
  - Added `orientation|screenSize|screenLayout|smallestScreenSize` to `MainActivity` `android:configChanges` so entering/exiting fullscreen or physically rotating the device never destroys the Activity, releases ExoPlayer, or resets playback to 0:00.
  - Removed the redundant root `SideEffect` in `MainActivity.kt` so theme recompositions never clobber immersive dark-canvas system bar icons while `MediaViewerScreen` is active.
- **Centralized Immersive Fullscreen Controller (`MediaViewerScreen.kt`):**
  - Hoisted `isVideoFullscreen` & orientation control into a single `MediaViewerScreen` controller so offscreen `HorizontalPager` neighbors (`beyondViewportPageCount = 1`) can never clobber orientation or reveal system bars.
  - Enforced sticky immersive bars (`BEHAVIOR_SHOW_TRANSIENT_BARS_BY_SWIPE`) across fullscreen, hidden-chrome viewing, and `ON_RESUME` re-entry, plus full-bleed display cutout mode (`LAYOUT_IN_DISPLAY_CUTOUT_MODE_ALWAYS` / `SHORT_EDGES`), locked `HorizontalPager` swiping while fullscreen, and wired top-bar Back and system Back to exit fullscreen before closing the viewer.
  - Guaranteed clean restoration of `SCREEN_ORIENTATION_UNSPECIFIED`, system bars, and theme-appropriate bar icon colors on viewer close.
- **Adaptive Landscape Controls, Smart Orientation & Fit/Fill Zoom (`LiquidVideoPlayer.kt`, `strings.xml`):**
  - Detected natural video aspect ratio via Media3 `onVideoSizeChanged` so landscape videos rotate to landscape fullscreen while vertical (9:16) videos open in borderless vertical fullscreen with a 1-tap Rotate button.
  - Added Fit vs. Fill (`RESIZE_MODE_FIT` / `RESIZE_MODE_ZOOM`) button and two-finger pinch-to-fill gesture with a transient mode badge, proper `AudioAttributes` focus & becoming-noisy handling, black shutter background, `displayCutoutPadding()`, and an inline single-row landscape scrubber so center `-10s / Play / +10s` controls never collide with the bottom control bar on compact landscape viewports.
<!-- LATEST_CHANGELOG_END -->

---

## How It Was Built (Product Biodata)

- **Language & UI:** 100% Native Kotlin + Jetpack Compose (Material 3) with custom Liquid Glass surfaces, 5 accent themes, and live `Follow Device` / `Dark` / `Light` appearance modes.
- **On-Device Engine:** Room SQLite (`AppDatabase` v5), Jetpack DataStore, Android WorkManager (foreground notification shade `Pause`/`Resume` controls), Coil, and AndroidX Media3 `1.5.1`.
- **Cloud & Metadata Architecture:** Direct HTTPS communication from your device to your personal Cloudinary node(s) and an encrypted Turso (LibSQL) metadata index.
- **Developer:** `@DollersOnHigh`

---

## Step-by-Step Installation & Setup Guide

### 1. Download & Install the APK
1. Open the [**Latest Release**](https://github.com/Simijaat/Cloudy-Pro-Releases/releases/latest) on your Android phone and download `Cloudy-Pro-v1.0.x.apk`.
2. Tap the downloaded APK to install. If prompted by Android, allow **Install unknown apps** for your browser.
3. For all future updates, Cloudy Pro will notify you automatically inside the app and verify the update's SHA-256 signature before installing in-place.

### 2. Sign Up & Connect Your Free Cloudinary Node
1. Open **Cloudy Pro**, create your account, and choose 2 recovery security questions.
2. Go to **Settings → Cloud Storage & Nodes**.
3. Tap **How to get Cloudinary keys?** inside the app (or sign up free at [cloudinary.com/users/register_free](https://cloudinary.com/users/register_free)).
4. Copy your **Cloud Name**, **API Key**, and **API Secret** from your Cloudinary Dashboard, tap **Add Node**, and save.
5. Configure your folder selection and large media rules in **Settings → Backup & Large Media**, then tap **Start Backup**!

---

## Privacy & Security Guarantees

- **Permanent Signing Certificate:** Every APK published in this repository is signed with the same release keystore and verified with a published **SHA-256** digest in `latest.json`.
- **Single-Device Session Lock (`1 ID = 1 Device`):** Signing into your account on a new device automatically signs out any older session.
- **Unique Node Ownership (`1 cloud_name = 1 Account`):** Your Cloudinary node cannot be linked by any other user.
- **Instant Local Lock:** Arm a `0ms` 4-digit PIN and Biometric fingerprint/face lock in **Settings → App Lock & Security**.
