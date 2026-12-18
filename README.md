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
### v1.0.28 (Build 128) — `2026-12-18T02:55:55Z`

- **Direct APK Download:** [`Cloudy-Pro-v1.0.28.apk`](https://github.com/Simijaat/Cloudy-Pro-Releases/releases/download/v1.0.28/Cloudy-Pro-v1.0.28.apk)
- **SHA-256 Checksum:** `4773eaf032bca7f1f366f9d13109fb4fe58b3d35f21ac914ba28712058c9e6cb`

**[2026-12-17] Flagship Motion, Dynamic App Icon Switcher, Delayed Biometrics & Appearance Engine Upgrade**

- **Dynamic App Icon Switcher (`res/drawable/`, `res/mipmap-anydpi-v26/`, `AndroidManifest.xml`, `AppIconManager.kt`):**
  - Created 4 crisp vector adaptive launcher icon sets (`DEFAULT`, `MINIMAL_ICE`, `PURE_WHITE`, `OBSIDIAN_BLACK`) plus monochrome icon layers.
  - Configured `<activity-alias>` entries (`.LauncherDefault` enabled by default, `.LauncherMinimalIce`, `.LauncherPureWhite`, `.LauncherObsidianBlack`) in `AndroidManifest.xml` while keeping `ACTION_SEND` / `ACTION_SEND_MULTIPLE` bound directly to `.MainActivity`.
  - Added `AppIconManager.switchAppIcon()` to safely call `TransferCoordinator.pauseAllActiveTransfers()` before switching, persist the active icon in DataStore, enable the target alias first, and disable other aliases with `PackageManager.DONT_KILL_APP`.
- **Signature Cold-Launch Logo Morph & Header Brand Continuity (`CloudyBrandLogo.kt`, `LaunchLogoMorphOverlay.kt`, `CloudyTopHeader.kt`, `MainActivity.kt`, `AppLockScreen.kt`, `AuthScreen.kt`, `MainShell.kt`, `AdminConsoleScreen.kt`):**
  - Added a unified vector cloud brand mark inside `CloudyTopHeader` across `AppLockScreen`, `AuthScreen`, `MainShell`, and `AdminConsoleScreen`, reporting its root window coordinates via `onGloballyPositioned`.
  - Implemented a process-once (`AtomicBoolean`) 3-stage `LaunchLogoMorphOverlay` (Stage 1 center icon showcase -> Stage 2 plate dissolve & mark tint -> Stage 3 spring `DampingRatioNoBouncy` / `StiffnessLow` translate + scale into the `CloudyTopHeader` logo slot) with a `1400ms` timeout fail-safe plus automatic skip for Share intents and `ANIMATOR_DURATION_SCALE == 0f`.
  - Added `CloudyTopHeader(showBrandLogo = true)` continuity to `AppLockScreen` and `AuthScreen`, removing the duplicate large mark on `AuthScreen` and relocating Forgot PIN / Log Out cleanly beneath the header on `AppLockScreen`.
- **Crash-Safe Delayed Biometric Unlock (`AppLockScreen.kt`):**
  - Gated automatic `BiometricPrompt` invocation on `isLaunchMorphComplete == true` plus a `900ms` settle delay, verifying `enteredPin.isEmpty()`, `!isUnlocked`, `Lifecycle.State.RESUMED`, and `!activity.isFinishing && !activity.isDestroyed` before prompting.
- **Upgraded `Appearance & Visuals` Engine (`ThemePreferences.kt`, `SessionStore.kt`, `AuthRepository.kt`, `MainViewModel.kt`, `Color.kt`, `Theme.kt`, `LiquidGlass.kt`, `CloudyToastHost.kt`, `MorphingBottomDock.kt`, `DeviceGalleryScreen.kt`, `SettingsScreen.kt`, `ThemeAppearanceScreen.kt`, `strings.xml`):**
  - Replaced the legacy theme card with segmented `System` | `Light` | `Dark` pills, an expandable `App Icon` selector with 4 live circular previews + confirmation prompt, and 5 Visual Mode toggles (`Cloudy Signature Theme` with 5 inline accent swatches, `AMOLED Mode` `#000000` canvas / `#0B0F17` cards, `Dynamic Color` Material You API 31+ mutually exclusive with Signature Theme, `Liquid Glass` translucent vs crisp solid M3 mode across surfaces/headers/docks/toasts, and `Material 3 Navigation Bar` toggling between `MorphingBottomDock` and `ClassicMaterial3BottomBar`) plus a real-time `LIVE PREVIEW` card.
- ================================================================================
- [2026-12-17 12:22] Sliding Liquid Glass Navigation Bar & Media3 Video Player Customization Overhaul
- ================================================================================
- **Sliding Liquid Glass Bottom Navigation Bar (`MorphingBottomDock.kt`):**
  - Upgraded BOTH `MorphingBottomDock` (`Material 3 Navigation Bar = ON`) and `ClassicMaterial3BottomBar` (`Material 3 Navigation Bar = OFF`) with a shared `SlidingTwoTabTrack` supporting smooth horizontal finger-slide tab switching via `detectHorizontalDragGestures`.
  - Safely inset horizontal gesture tracking (`>= 24.dp` from screen edges) so Android's system predictive Back edge gesture is never intercepted.
  - Animated a translucent `Liquid Glass` active lens pill with bright top rim highlight (or crisp tonal M3 pill when `Liquid Glass` is OFF) using `spring(dampingRatio = 0.78f, stiffness = 420f)`, firing `HapticFeedbackType.TextHandleMove` when crossing the 50% midpoint and snapping cleanly on release while preserving tap switching and scroll-collapse.
- **Flagship Media3 Video Player Overhaul (`ThemePreferences.kt`, `SessionStore.kt`, `AuthRepository.kt`, `MainViewModel.kt`, `Color.kt`, `Theme.kt`, `PlayerStyleControls.kt`, `LiquidVideoPlayer.kt`, `MediaViewerScreen.kt`, `ThemeAppearanceScreen.kt`, `SettingsScreen.kt`, `MainShell.kt`, `MainActivity.kt`, `strings.xml`):**
  - Added 5 persisted `PlayerButtonStyle` presets (`EXPRESSIVE_PILL`, `LABELED_PILL`, `CLASSIC_CIRCLE`, `SOFT_SQUIRCLE`, `SOFT_OVAL`) with high-contrast dark frosted glass containers, `1.dp` hairline borders, and `0.94f` scale-press feedback (`StyledPlayerTransportRow`).
  - Added 3 persisted `SeekbarStyle` renderers (`DEFAULT`, `WAVY` with battery-safe playback-only sine wave animation, `WAVEFORM` sculpted envelope contour) with exact tap-to-seek, drag scrubbing, and elapsed/remaining (`0:00 / -3:38`) time display (`StyledVideoSeekbar`).
  - Added full-open (`skipPartiallyExpanded = true`) `PlayerButtonStylePreviewSheet` and `SeekbarStylePreviewSheet` with live dark previews + `Cancel` / `Apply` pills, accessible both from `Appearance & Visuals` and from the Video Player's top-right `⋮` overflow menu (`ViewerTopBar`).
  - Added the balanced 3-segment glass utility bar (`VideoUtilitySegmentBar`) below the seekbar for `Speed` (`1x` -> `1.25x` -> `1.5x` -> `2x` -> `0.5x`), `Mute/Unmute`, and `Loop/Repeat`, alongside `3.5s` auto-hide, single-tap reveal, double-tap left/right `±10s` seek indicators, and vertical left/right brightness & volume swipe gestures.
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
