# Fluent 11 — Android build

This repository contains the Android launcher project extracted from the uploaded `grok-workspace.zip`.

## Build APK

1. Open the **Actions** tab.
2. Select **Build Fluent 11 Android APK**.
3. Open the latest successful run.
4. In **Artifacts**, download `Fluent11-Android-APK`.

The workflow rebuilds the Android project with JDK 17, Gradle 8.7, Android SDK 34 and publishes the installable debug APK.

## Project details

- Gradle project: `android-launcher/`
- Application ID: `com.fluent11.launcher`
- Minimum Android version: API 26
- Target Android version: API 34
- Output: `app-debug.apk`

The debug APK is suitable for device testing. It is not a Play Store release-signed APK.
