# TennisShot AI — Android APK Starter

Project Android Kotlin + CameraX. GitHub Actions builds a debug APK automatically; Android Studio is not required on your computer.

## Build APK with GitHub

1. Create or open the GitHub repository `TennishotAI`.
2. Upload the **contents** of this folder to the repository root (including the hidden `.github` folder).
3. Commit the files to branch `main`.
4. Open the **Actions** tab and select **Build TennisShot AI APK**.
5. Wait for the workflow to finish with a green Success status.
6. Open the workflow run and download `TennisShotAI-debug-apk` under Artifacts.
7. Extract the downloaded artifact ZIP and install `app-debug.apk` on your Android phone.

You can also start a build manually from Actions → Build TennisShot AI APK → Run workflow.

## Included in this starter

- Kotlin Android application.
- Camera permission handling.
- Live rear-camera preview using CameraX.
- GitHub Actions workflow that builds and uploads a debug APK.

## Important limitation

This is a **camera-preview starter**, not the completed AI tennis analyzer. Player pose detection, tennis-ball detection/tracking, trajectory analysis, recorded-video analysis, and cloud processing are not implemented yet. Those require integrating and validating suitable AI models and processing pipelines. The current APK must not be represented as having those AI capabilities.

Minimum Android version: Android 10 (API 29). Debug APK is for testing, not Play Store release.
