# MISSILE Android App

This folder contains a Kotlin Android Studio project that wraps the live MISSILE web app at:

- `https://emissile.vercel.app`

## What it does

- Opens MISSILE inside an Android `WebView`
- Keeps `emissile.vercel.app` links inside the app
- Opens external links in other apps/browser
- Supports file uploads through the system picker
- Grants camera/microphone/web permissions for calls
- Handles the custom `emissile` URL scheme and `https://emissile.vercel.app/*` links

## Open In Android Studio

1. Open Android Studio
2. Choose `Open`
3. Select the `android-app` folder
4. Let Gradle sync
5. Run on a device or emulator

## Notes

- This preserves the exact live web UI instead of rewriting MISSILE natively.
- Google login/call behavior still depends on the web app and native device/browser behavior.
- If you want a fully native Android experience later, this project can be used as the first shell and expanded.
