# LUMO EDGE — STANCEMOVEMENT (Android V1.0)

This is a native Android starter app project. It includes a dark/teal dashboard, image picker, screenshot preview, demo analysis state, and a small local recent-activity record.

## Important honesty about this build
- Screenshot upload and preview work locally on-device.
- The current analysis is **DEMO MODE only**. It does not use computer vision, an AI model, a broker, or live market data. It intentionally does not claim to generate genuine BUY/SELL signals.
- Do not use demo output to make financial decisions.
- A production AI integration requires a secure backend and an AI provider. Do not put API keys inside the Android app.

## Build an installable APK for free with GitHub Actions
1. Create/sign in to a GitHub account and create a new empty repository named `lumo-edge-android`.
2. Upload the contents of this project folder to the repository (the `.github/workflows/build-apk.yml` file must be included).
3. Open the repository's **Actions** tab and enable workflows if prompted.
4. Run **Build LUMO EDGE APK** using **Run workflow** (or push to `main`).
5. When the workflow completes, open the run and download the `LUMO-EDGE-debug-APK` artifact. Unzip it to get `app-debug.apk`.
6. Transfer the APK to your Android phone and install it. Android may ask you to allow installation from that source. Only install APKs you built or trust.

For a release suitable for public distribution, create a properly signed release build and test it on multiple Android devices. A debug APK is for testing, not a polished public release.

## Local build
Requires JDK 17 and Gradle 8.9+; run `gradle assembleDebug` from the project root.
