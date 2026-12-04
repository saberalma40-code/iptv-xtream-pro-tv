# XTREME IPTV PRO — Android build

This repository wraps the supplied single-file HTML app in Capacitor and builds a **debug APK** using GitHub Actions. The Windows computer is only used to upload the files; Android compilation runs on GitHub-hosted Ubuntu.

## Build on GitHub

1. Create a new empty repository on GitHub (for example `xtreme-iptv-pro`).
2. Upload the **contents** of this folder to the repository root. Keep the `.github/workflows/android-apk.yml` path exactly as shown. If GitHub's upload page hides dot-folders, create `.github/workflows` in the repository and add `android-apk.yml` there using **Add file → Create new file**.
3. Open the repository's **Actions** tab and enable Actions if GitHub asks.
4. Choose **Build XTREME IPTV PRO APK** → **Run workflow** → **Run workflow**.
5. Wait for the run to finish successfully. Open the completed run and download the artifact named `XTREME-IPTV-PRO-debug-APK`. Extract it; the APK is `app-debug.apk`.
6. Transfer the APK to your Android phone and install it. Android may ask you to allow installation from that file manager/browser.

## Notes

- This workflow creates a **debug APK** for testing, not a Play Store release or a signed production APK.
- The app uses HLS.js from jsDelivr and makes IPTV server requests. Playback depends on the playlist/provider, network access, CORS/server behavior, and the Android WebView. Test M3U URL, file import, Xtream login, playback, and external-player behavior on the target phone.
- Use only IPTV streams and playlists you are authorized to access.
- Android application ID: `com.xtremeiptv.pro`.
