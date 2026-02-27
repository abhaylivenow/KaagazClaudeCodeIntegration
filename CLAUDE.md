# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Build Commands

```bash
# Build the project
./gradlew build

# Build debug APK
./gradlew assembleDebug

# Build release APK
./gradlew assembleRelease

# Run unit tests
./gradlew test

# Run a single unit test class
./gradlew test --tests "abhay.live.now.kaagazclaudecodetestintegration.ExampleUnitTest"

# Run instrumented tests (requires connected device or emulator)
./gradlew connectedAndroidTest

# Lint
./gradlew lint
```

## Architecture

This is a single-activity Android app using Jetpack Compose with Material3.

- **Package:** `abhay.live.now.kaagazclaudecodetestintegration`
- **Min SDK:** 24 (Android 7.0), **Compile/Target SDK:** 36 (Android 15)
- **Language:** Kotlin 2.0.21, **JVM target:** 11

**Entry point:** `MainActivity.kt` — extends `ComponentActivity`, sets Compose content via `setContent {}`, uses `enableEdgeToEdge()`.

**UI layer:** All UI is in Jetpack Compose. Theme lives in `ui/theme/` (Color.kt, Theme.kt, Type.kt) using Material3 with dynamic color support (Android 12+) and automatic dark/light mode switching via `isSystemInDarkTheme()`.

**Dependencies** are managed via the version catalog at `gradle/libs.versions.toml`. Key libraries: `androidx.core-ktx`, `lifecycle-runtime-ktx`, `activity-compose`, `compose-bom` (2024.09.00), `material3`.

**Testing:** JUnit4 for unit tests, AndroidJUnit4 + Espresso + `ui-test-junit4` for instrumented tests.
