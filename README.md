# GPS Licensing Android APK (phone-only build)

This is a minimal Android WebView wrapper for your existing website:
https://gps.fuudpanda.workers.dev/

It loads the live website; it does not copy the website/backend into the APK and does not add new licensing APIs.

## Build from an Android phone using GitHub

1. Download and extract this ZIP on your phone.
2. Open https://github.com/ and sign in.
3. Create a new repository, for example `gps-licensing-apk`. Public or private is your choice.
4. Upload the **contents** of this extracted folder to the repository root. Keep the `.github/workflows/build-apk.yml` path intact. If GitHub mobile upload hides dot-folders, use your browser's desktop-site option or GitHub's web upload flow that preserves `.github`.
5. Open the repository's **Actions** tab.
6. Select **Build GPS Licensing APK** and tap **Run workflow**. A push to `main` also triggers a build.
7. Wait for the workflow to finish successfully.
8. Open the completed workflow run, find **Artifacts**, and download `GPS-Licensing-debug-APK`.
9. Extract the downloaded artifact ZIP. Install `app-debug.apk` on your Android phone. Android may ask you to allow installation from that browser/file manager.

## Important

- This produces a **debug APK** for testing, not a Play Store release.
- The app needs internet access and loads the website each time; it is not an offline copy.
- The WebView permits JavaScript and DOM storage because modern dashboards commonly need them. It blocks cleartext HTTP and mixed content.
- Links outside `gps.fuudpanda.workers.dev` open in the phone browser.
- Do not put API secrets, signing keys, or passwords in this repository.
- Before using it with real license keys, test login, forms, downloads, HWID actions, and any token workflow on the APK.
- If the website uses pop-ups, file uploads, camera/location permissions, or downloads, those need additional WebView handling; this starter intentionally does not grant those capabilities.

## Build versions

Android Gradle Plugin 8.7.3, Gradle 8.9, JDK 17, compile SDK 35.
