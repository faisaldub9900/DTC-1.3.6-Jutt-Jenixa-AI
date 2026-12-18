# DTC 1.3.6 Jutt — Jenixa AI Android App

This repository contains the uploaded Jenixa AI Android APK Builder source archive.

## Current repository layout
- `Jenixa_AI_Android_APK_Builder_DTC_TP_SL_Custom_Icon.zip` — original uploaded source package (preserved unchanged).
- `.github/workflows/build-android-apk.yml` — extracts the archive and builds a debug Android APK with GitHub Actions.

## Build the Android APK
1. Deploy the Jenixa web application to Netlify and copy its HTTPS URL.
2. Open the **Actions** tab.
3. Select **Build DTC 1.3.6 Jutt Android APK**.
4. Choose **Run workflow** and enter the deployed URL in `app_url`.
5. Download the `DTC-1.3.6-Jutt-Android-APK` artifact when the run succeeds.

The workflow extracts the original archive into the runner, installs dependencies, configures Capacitor with the supplied hosted app URL, and builds `app-debug.apk`.

## Important
The uploaded ZIP is source code and build setup, not an APK. A deployed HTTPS app URL is required because the Android wrapper loads the hosted web application. This repository workflow does not claim that the APK has been built until a successful Actions run is completed.

Trading signals are analytical estimates, not financial advice. No profit is guaranteed and the app does not place real-money trades.
