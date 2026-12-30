# Changelog

## [1.0.0] - Stage 7: Final QA, Privacy Verification & Release Configuration (Implemented — Uncompiled in Sandbox)
### Added
- **Resilience, Performance & Stress Test Suite (`DownloadResilienceAndStressTest`)**:
  - 16-connection segmented stress download (~8.5 MB) verified via SHA-256 + zero stray `.part` cleanup.
  - Abrupt mid-body socket disconnect recovery (`SocketPolicy.DISCONNECT_DURING_RESPONSE_BODY`) + SHA-256 verification.
  - Simulated process-termination recovery (`DownloadScheduler.restoreInterruptedDownloads()`) preserving completed/partial segments on disk.
  - Live Wi-Fi-only policy cellular block & Wi-Fi resume verification, insufficient storage pre-flight failure, and `TokenBucketRateLimiter` accuracy test.
- **Automated Privacy & Security Regression Suite (`PrivacyAndSecurityAuditTest`)**: Verifies zero forbidden permissions in `AndroidManifest.xml`, `allowBackup="false"`, global `cleartextTrafficPermitted="false"`, and zero tracking/ad/FFmpegKit dependencies.
- **Android Instrumented Room Suite (`AppDatabaseInstrumentedTest`)**: Verifies atomic download/segment transactions, `ON DELETE CASCADE`, `ON DELETE SET NULL`, and browser/favorites persistence.
- **Release Packaging & Final Feature Polish**:
  - Opt-in release signing via `keystore.properties` or environment variables in `app/build.gradle.kts`, `keystore.properties.example`, `.gitignore`, and hardened R8 `app/proguard-rules.pro`.
  - Storage Access Framework (`OpenDocumentTree`) default download folder selector in `SettingsScreen`.
  - User-controlled opt-in automatic clipboard link detection banner on `HomeScreen` (off by default).
  - Runtime Android 13+ `POST_NOTIFICATIONS` request in `MainActivity`.
  - Complete documentation deliverables: `docs/IMPLEMENTED_FEATURES.md`, `docs/QA_AND_PRIVACY_REPORT.md`, and final `README.md`.

## [0.6.0-stage6] - Stage 6: Local Audio Extraction & Media Processing
- Zero-FFmpegKit local audio extraction (`Media3AudioExtractor` lossless preservation + `MediaCodecAudioTranscoder` 96–320 kbps AAC + runtime MP3 capability probe), `AudioSizeEstimator`, `AudioExtractionWorker`, Media Library UI, and unit tests.

## [0.5.0-stage5] - Stage 5: Modular Platform Integration
- Pure-Kotlin `SimpleJsonParser`, stateless `OEmbedClient`, upgraded YouTube/TikTok/Instagram/Facebook/Snapchat connectors, fault-isolated `PlatformRouter`, Support Matrix dialog, `docs/PLATFORM_SUPPORT.md`, and `MockWebServer` tests.

## [0.4.0-stage4] - Stage 4: Media Management & AndroidX Media3 Player
- AndroidX Media3 `MediaPlaybackService` (`MediaSessionService`), custom fullscreen/speed/volume/seek/queue `PlayerScreen`, full Media Library search/sort/folders/rename/move/delete/share/details/metadata + unit tests.

## [0.3.0-stage3] - Stage 3: Full Internal Browser
- Hardened multi-tab Android WebView (`BrowserWebViewPool`), private browsing isolation, Room-backed bookmarks & history, share link, and cookie-free download handoff + unit tests.

## [0.2.0-stage2] - Stage 2: Advanced Multi-Connection Segmented Download Engine
- Parallel HTTP Range + `If-Range`/`ETag` segmented downloader, single-connection fallback, atomic `FileMerger` with SHA-256 verification, `TokenBucketRateLimiter`, `DownloadScheduler`, `DownloadForegroundService`, `DownloadRecoveryWorker`, and `MockWebServer` integration tests.

## [0.1.0-stage1] - Stage 1: Foundation
- Complete Clean Architecture Android project, Gradle Version Catalog, 7-entity Room DB, DataStore Preferences, Hilt DI, Material 3 dark/light theme, RTL-ready strings, and Stage 1 unit tests.
