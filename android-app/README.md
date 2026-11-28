# BAND Android app

This project is a native Android WebView shell for the live BD2026 platform.

- App label: BAND
- Application ID: `ir.bd2026.band`
- Website loaded by the app: `https://bd2026.ir/`
- Minimum Android version: Android 6.0 (API 23)

## Build

The GitHub Actions workflow `.github/workflows/android-apk.yml` builds a debug APK on pushes to the `android-band-app` branch or when manually started from the Actions tab.

The generated debug artifact is named `BAND-debug-APK`. It is for development checks only and is not the store release.

## Signed release build

The same workflow can also build a signed release APK and Android App Bundle (AAB), but only after the repository owner configures these GitHub Actions repository secrets:

- `BAND_UPLOAD_KEYSTORE_BASE64`: Base64-encoded upload keystore file
- `BAND_UPLOAD_STORE_PASSWORD`: keystore password
- `BAND_UPLOAD_KEY_ALIAS`: key alias
- `BAND_UPLOAD_KEY_PASSWORD`: key password

Create and keep the upload keystore securely on the owner's own computer. Never commit the keystore or passwords to the repository, and never send them in chat. Keep a secure offline backup: losing the upload key can complicate future updates. For Google Play, use Play App Signing and register this key as the upload key. The resulting AAB is an upload package; Google Play generates device-specific APKs.

If the secrets are not configured, the workflow skips the signed release steps and only produces the debug APK.

## Live website updates

Changes published to the official website are loaded by the app when it opens or reloads. Changes to native Android code, app identity, permissions, or bundled resources require a new app build.

## Testing before any public release

Validate login/session persistence, video playback and fullscreen, upload/file selection, external platform links, payment redirects, and back navigation on physical Android devices. Review Google Play Console / Play Protect feedback before distribution. A release signature alone does not guarantee that Play Protect will approve an app.
