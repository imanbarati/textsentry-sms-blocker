# textsentry-sms-blocker

AI-powered SMS and notification spam blocker for Android.

## What it does

- Notification listener service feeds messages into a filter engine (`service/TextSentryNotificationListener`, `data/classifier/TextSentryFilterEngine.kt`).
- Pluggable AI classifier with a placeholder implementation (`data/classifier/AiClassifierRepository.kt`).
- User rules and filtered-message history in Room (`data/local/CustomRuleEntity.kt`, `FilteredMessageEntity.kt`).
- Accepts shared text via ACTION_SEND from other apps.

## Stack

Kotlin + Jetpack Compose (Material 3), Room + KSP, Android SDK 36 / minSdk 24 (`app/build.gradle.kts`).

## Source map

`app/src/main/java/com/example/` contains the data, engine/core, domain and UI packages listed above; resources are under `app/src/main/res/`.

## Build and run

The Gradle wrapper is **not** checked in. Open this folder in Android Studio with SDK 36 installed and run the `app` configuration, or generate a wrapper with `gradle wrapper` first.

- `./gradlew test` — local unit tests (`app/src/test/`)
- `./gradlew connectedAndroidTest` — instrumentation tests on a device/emulator (`app/src/androidTest/`)

Debug builds use the bundled `debug.keystore`. Release signing is configured in `app/build.gradle.kts`: set `KEYSTORE_PATH`, `STORE_PASSWORD` and `KEY_PASSWORD` (alias `upload`).

## Configuration

See `.env.example`. `GEMINI_API_KEY` is only needed if this app calls Gemini directly; AI Studio injects it from Secrets at runtime and it is not packaged unless explicitly enabled. Other endpoints and credentials are configured in-app where applicable.

## Status

Prototype export: `versionCode 1`, `versionName 1.0`. No APK/AAB is committed to this repository.
