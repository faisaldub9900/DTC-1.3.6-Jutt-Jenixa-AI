# DTC 1.3.6 Jutt — Jenixa AI Android App

This repository contains the uploaded Jenixa AI Android source archive and a GitHub Actions workflow for building a debug APK.

## Repository files
- `Jenixa_AI_Android_APK_Builder_DTC_TP_SL_Custom_Icon.zip` — original source package (preserved unchanged).
- `.github/workflows/build-android-apk.yml` — extracts the source, builds the web app locally, packages the local web assets with Capacitor, and builds the Android APK.

## Build the Android APK on GitHub
1. Open the **Actions** tab.
2. Select **Build DTC 1.3.6 Jutt Android APK**.
3. Choose **Run workflow** to start a build manually. A push changing the workflow or source ZIP on `main` also starts a build.
4. When the run succeeds, open the run and download the `DTC-1.3.6-Jutt-Android-APK` artifact.

No Netlify URL or external hosted app URL is required by this workflow. It builds the web assets from the uploaded source archive and bundles them into the Android app.

## Build output
The workflow uploads `app-debug.apk` as a GitHub Actions artifact. The uploaded ZIP remains the original source archive; it is not itself an APK.

Trading signals are analytical estimates, not financial advice. No profit is guaranteed and the app does not place real-money trades.
