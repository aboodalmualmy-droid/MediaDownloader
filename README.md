# Media Downloader (v1.0.0)

A private, offline-first personal Android media downloader, multi-connection segmented download manager, hardened internal browser, Media3 player, media library, and local audio extractor built natively in **Kotlin** and **Jetpack Compose (Material 3)**.

## All 7 Stages Implemented

1. **Stage 1 — Foundation**: Clean Architecture + MVVM, Gradle Kotlin DSL Version Catalog, 7-entity Room database with foreign keys/indices/transactions, DataStore Preferences, Hilt DI, Material 3 Dark/Light theme, English + Arabic RTL resources.
2. **Stage 2 — Segmented Download Engine**: Multi-connection HTTP Range engine (`1–16` connections, default `4`), `If-Range`/`ETag` validation, mid-segment pause/resume, automatic single-connection fallback, atomic `FileMerger` + SHA-256 verification, `TokenBucketRateLimiter`, `DownloadScheduler` (concurrency + Wi-Fi policy), `DownloadForegroundService`, and `DownloadRecoveryWorker`.
3. **Stage 3 — Internal Browser**: Hardened multi-tab Android `WebView` pool, private browsing isolation, Room bookmarks & history, Share Link, and cookie-free download-link handoff.
4. **Stage 4 — Media Management & Player**: AndroidX Media3 `MediaSessionService` background audio playback, full ExoPlayer UI (fullscreen, seek, speed, volume, queue), Media Library (Videos/Audio/Images/Other/Custom Folders, search, sort, favorites, rename, move, delete, share, metadata details).
5. **Stage 5 — Modular Platform Integration**: Fault-isolated connectors for Direct HTTP, YouTube, TikTok, Instagram, Facebook, and Snapchat using official public oEmbed metadata previews where permitted and honest compliance-first responses.
6. **Stage 6 — Local Audio Extraction**: Zero-FFmpegKit background audio extraction via Media3 `Transformer` (lossless M4A preservation) and native `MediaCodec` (96–320 kbps AAC transcoding + runtime-probed MP3 capability), WorkManager progress & cancellation, size estimation.
7. **Stage 7 — Final QA, Privacy Audit & Release Packaging**: 16-connection stress & disconnect/crash recovery tests, automated privacy audit tests, instrumented Room DB tests, R8 ProGuard rules, and opt-in release signing configuration.

## Environment Limitation Notice

This repository was created and statically verified in a sandbox without `ANDROID_HOME`, `javac`, `kotlinc`, or Gradle installed. **No `.apk` binary has been compiled inside the sandbox and no Gradle/JUnit test run has been executed here.** Follow the exact steps below to run tests and generate both Debug and Release APKs locally.

## Reproducible Local Build & Test Instructions

### Prerequisites
- **Android Studio** Ladybug (2024.2+) or Meerkat
- **JDK 17**
- **Android SDK API 35** (`compileSdk = 35`, `minSdk = 26`)

### 1. Run Automated Unit, MockWebServer & Privacy Audit Tests
```bash
gradle testDebugUnitTest
```

### 2. Run Android Instrumented Room Database Tests (with device/emulator connected)
```bash
gradle connectedDebugAndroidTest
```

### 3. Build Debug APK (Private Sideloading)
```bash
gradle assembleDebug
```
Output APK: `app/build/outputs/apk/debug/app-debug.apk`

### 4. Build Signed Release APK (Minified with R8)
1. Generate a private personal signing keystore once:
   ```bash
   keytool -genkeypair -v -keystore release-keystore.jks      -keyalg RSA -keysize 2048 -validity 10000 -alias mediadownloader
   ```
2. Copy `keystore.properties.example` to `keystore.properties` (git-ignored) and fill in your credentials (or export `RELEASE_STORE_FILE`, `RELEASE_STORE_PASSWORD`, `RELEASE_KEY_ALIAS`, `RELEASE_KEY_PASSWORD`).
3. Build the release APK:
   ```bash
   gradle assembleRelease
   ```
Output APK: `app/build/outputs/apk/release/app-release.apk`

## Documentation Index
- [Architecture & Dependency Audit](docs/ARCHITECTURE.md)
- [Implemented Features](docs/IMPLEMENTED_FEATURES.md)
- [Platform Support & Compliance Limitations](docs/PLATFORM_SUPPORT.md)
- [QA, Testing & Privacy Verification Report](docs/QA_AND_PRIVACY_REPORT.md)
- [Changelog](CHANGELOG.md)
