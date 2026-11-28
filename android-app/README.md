# BAND Android app

This project is a native Android WebView shell for the live BD2026 platform.

- App label: BAND
- Application ID: `ir.bd2026.band`
- Website loaded by the app: `https://bd2026.ir/`
- Minimum Android version: Android 6.0 (API 23)

## Build

The GitHub Actions workflow `.github/workflows/android-apk.yml` builds a debug APK when changes are pushed to the `android-band-app` branch, or when manually started from the Actions tab.

The generated artifact is named `BAND-debug-APK`.

## Live website updates

Changes published to the official website are loaded by the app when it opens or reloads. Changes to native Android code, app identity, permissions, or bundled resources require a new app build.

## Important

This is a test build, not a store-ready release. Before publication, validate login/session persistence, video playback and fullscreen, upload/file selection, external platform links, payment redirects, and back navigation on physical Android devices. A signed release build and Android App Bundle (AAB) are required for store submission.
