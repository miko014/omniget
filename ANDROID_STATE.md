# Android build state (fork: miko014/omniget, branch: android-apk)

Everything here is about building the native Android app in `mobile/` and shipping an APK.
Source project: github.com/tonhowtf/omniget (GPL-3.0). The fork keeps the licence and credits.

## Done and pushed

1. `.github/workflows/android-apk.yml` — builds the APK on GitHub Actions:
   - JDK 17, runner's preinstalled Android SDK, NDK 28.2.13676358
   - `sdkmanager` is NOT on PATH on the runner: use `$ANDROID_HOME/cmdline-tools/*/bin/sdkmanager`
   - the platform package is `platforms;android-37.0` (with the minor version), not `platforms;android-37`
   - `rustup target add aarch64-linux-android x86_64-linux-android` explicitly (the dtolnay action's `targets:` input alone did not take effect)
   - runs `mobile/scripts/build-rust-android.sh` then `mobile/scripts/android-engine/build.sh`
   - `mobile/android/gradlew assembleDebug`, then creates a GitHub Release with the APK
   - triggers: `workflow_dispatch`, or push to `android-apk`. Concurrency cancels older runs.
2. Branding:
   - launcher icon: yellow (#FFC400) background with a dark download arrow; `res/drawable/ic_launcher_{background,foreground,monochrome}.xml` (adaptive icon, works on all densities; project has no raster mipmaps and minSdk is 26)
   - app label: `app_name` = "Meidoz dl", share sheet label "Download with Meidoz dl", About screen uses `R.string.app_name`
   - About screen: Facebook link (facebook.com/meido0) added; the existing "GitHub" row now opens the upstream repo (it was an empty onClick)

## Committed locally, NOT pushed (a push would cancel the running build)

- commit `a98237e` "WIP: no-watermark default for TikTok/Douyin":
  - core `config.rs`: new `no_watermark: bool` setting (default true)
  - core `queue.rs`: `no_watermark` is now `preset has NoWatermark` OR `(host is tiktok/douyin AND setting is on)`
  - `types.rs`: `MobileSettings.no_watermark`
  - NOT yet done: `lib.rs` mapping (settings() / set_settings patch `"noWatermark"`), the Settings toggle in `SettingsScreens.kt`, and the strings.
  - NOT compiled yet. Push it only after the current APK run finishes.

## Not started

- Arabic UI: `res/values-ar/strings.xml` (Android falls back to English per string, so a partial file is safe). Core-generated messages come from `crates/omniget-mobile-core/src/i18n.rs`, whose `Lang` enum has zh-CN/en/zh-TW/ja/ko/es/fr/de and no Arabic, so task states and errors stay non-Arabic until that table grows.
- Quality quick buttons in the composer (`ui/downloads/Composer.kt`): the composer already has `FmtChoice` (Best/1080p/720p/MP3/WEBM/MKV/Keep/AAC) behind a chip + menu; the change is to surface Best/1080p/720p/Audio as one-tap chips.

## Rebuild / re-run

```bash
# local check (needs Rust + cargo-ndk + NDK + JDK 17 + Android SDK)
bash mobile/scripts/build-rust-android.sh
bash mobile/scripts/android-engine/build.sh
cd mobile/android && ./gradlew assembleDebug

# CI: push to the android-apk branch, or dispatch the workflow on that ref
```
