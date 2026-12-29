# Filter Jar Distribution — Android project

This is an Android WebView wrapper around the offline `index.html` distribution tracker.

## Build an installable APK without Android Studio (phone-friendly cloud build)

1. Sign in to GitHub in Chrome and create a **new repository**. A private repository is fine.
2. Upload the **contents** of this project folder to the repository (the `app`, `.github`, `build.gradle.kts`, `settings.gradle.kts`, and `gradle.properties` items should be at the repository root).
3. Open the repository's **Actions** tab. If prompted, enable GitHub Actions.
4. Select **Build Filter Jar Distribution APK** and tap **Run workflow**. If the workflow does not appear yet, make a small commit or upload the files again; the workflow file must be at `.github/workflows/android-apk.yml` on the default branch.
5. Wait for the run to finish with a green check mark. Open the completed run and find **Artifacts**.
6. Download `Filter-Jar-Distribution-APK`, extract the downloaded artifact ZIP, then tap `app-debug.apk` to install it on your Android phone.
7. If Android asks, allow Chrome or Files to **Install unknown apps** for this one-time installation.

The APK produced by this workflow is a debug-signed APK suitable for direct installation/testing. It is not a Play Store release build.

## Build locally

Requires JDK 17, Android SDK Platform 35, Build Tools 35.0.0, and Gradle 8.9. Run `gradle assembleDebug` from this folder. The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.
