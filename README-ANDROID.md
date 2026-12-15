# Simple IPTV Player — Android APK build

This folder adds an Android build to the existing Simple IPTV Player project while retaining the desktop Electron configuration.

## Build an APK using GitHub Actions

1. Copy the contents of this folder into the root of your existing `MOIPTV` GitHub repository, merging/replacing files when prompted. Keep your existing `main.js` and desktop workflow.
2. Commit and push the changes to the `main` branch.
3. Open the repository's **Actions** tab.
4. Select **Build Android APK**.
5. Click **Run workflow** and wait for the job to finish.
6. Open the successful run and download the artifact named `Simple-IPTV-Player-Android-APK`.
7. Extract the downloaded ZIP. It contains `app-debug.apk`. Transfer it to your Android device and install it. You may need to allow installation from that source.

The APK is a debug-signed APK intended for direct testing/installation. A Play Store release needs a separately configured release signing key.

## Important notes

- The Android app uses the same supplied IPTV HTML interface in a Capacitor WebView.
- The default playlist remains `https://iptv-org.github.io/iptv/index.m3u`.
- HLS.js is loaded from jsDelivr in the current HTML, so internet access is required.
- Some playlist servers block cross-origin requests (CORS); in that case use the Upload M3U file option.
- Playback compatibility depends on the stream format, Android WebView/device codecs, and provider restrictions.
- Only use playlists and streams you are authorized to access.
