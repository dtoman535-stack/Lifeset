# LIFESET Android MVP 1.0

A simple bilingual (Hindi/English) Android WebView app. Tasks, shopping items and bills are stored locally on the device using browser localStorage. No account or cloud sync is included.

## Build APK with GitHub Actions
1. Upload all files and folders in this project to the root of your GitHub repository (keep `.github/workflows/build-apk.yml`).
2. Open the repository's **Actions** tab.
3. Select **Build LIFESET APK** and tap **Run workflow** (or wait for the push-triggered build).
4. Open the completed workflow run and download the `LIFESET-debug-apk` artifact. Extract it to get `app-debug.apk`.
5. Install the APK on your Android phone. Android may ask you to allow installation from the browser/file manager you used; only proceed if you trust the APK you built from this repository.

## Current MVP limitations
- This is an initial prototype, not a production release.
- Data stays on this device; clearing app data can erase it.
- Scheduled/background reminders, voice input, family sharing, cloud backup and bill payment integrations are not implemented.
- The debug APK is for testing. A signed release build is needed for public distribution.
