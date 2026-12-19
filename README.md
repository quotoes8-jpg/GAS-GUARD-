# GASGUARD — Native Android Studio Project
**Tagline:** SMART MONITORING. SMARTER SAFETY.  
**Package:** `com.gasguard.app`

## Stack
- Kotlin + Jetpack Compose + Material 3
- MVVM + Coroutines & StateFlow
- Firebase Authentication (Email/Password)
- Firebase Realtime Database (`users/{uid}/device01`)
- Firebase Cloud Messaging (FCM via secure Cloud Function backend)

## Setup Instructions
1. Open this folder in **Android Studio Hedgehog / Ladybug or newer**.
2. Create a Firebase project at https://console.firebase.google.com/
3. Enable **Authentication → Email/Password**, **Realtime Database**, and **Cloud Messaging**.
4. Register Android app with package name `com.gasguard.app`.
5. Download `google-services.json` and place it inside `app/google-services.json`.
6. Deploy the Realtime Database rules from `database.rules.json`.
7. Optionally deploy `functions/index.js` to Firebase Cloud Functions so FCM alerts are sent securely server-side (never store server keys inside the Android APK!).
8. Replace `app/src/main/res/drawable/ic_gasguard_logo.png` with your GASGUARD icon asset.
9. Sync Gradle and run on an Android 8.0+ (API 26+) device or emulator.

## Build Debug / Release APK
```bash
./gradlew assembleDebug
# Output: app/build/outputs/apk/debug/app-debug.apk

./gradlew assembleRelease
# Configure signingConfig in app/build.gradle.kts before Play Store release
```

## MQ-2 Safety Disclaimer
MQ-2 is a general combustible gas/smoke analog sensor and cannot identify specific gases (LPG, methane, hydrogen, etc.). Raw ADC values (0–4095) are uncalibrated and must never be displayed as PPM or gas-specific percentages. Do not rely solely on this app as a certified life-safety alarm.
