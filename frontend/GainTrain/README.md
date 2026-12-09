# GainTrain Mobile (`frontend/GainTrain/`)

Kotlin Multiplatform (KMP) and Compose Multiplatform mobile client for **GainTrain** (targeting Android and iOS).

Full architecture guidelines, naming conventions, and feature-layer examples live in `../../docs/kmp-architecture.md`.

## App Structure

```text
frontend/GainTrain/
├── androidApp/                         #Android app entry point (MainActivity, manifest, resources)
├── iosApp/                             #iOS / Xcode wrapper project (SwiftUI host + Shared framework)
├── shared/
│   ├── src/
│   │   ├── commonMain/
│   │   │   ├── kotlin/com/gaintrain/
│   │   │   │   ├── app/
│   │   │   │   │   ├── navigation/
│   │   │   │   │   └── App.kt          #Shared Compose root composable
│   │   │   │   ├── core/
│   │   │   │   │   ├── common/
│   │   │   │   │   ├── designsystem/
│   │   │   │   │   │   ├── components/
│   │   │   │   │   │   └── theme/
│   │   │   │   │   ├── di/
│   │   │   │   │   ├── model/          #Shared domain enums (WorkoutType, SessionStatus, etc.)
│   │   │   │   │   ├── network/
│   │   │   │   │   └── security/
│   │   │   │   └── feature/            #Feature packages (auth, plans, schedule, etc.) added per feature
│   │   │   └── composeResources/       #Shared drawables and Compose resources
│   │   ├── androidMain/                #Android-specific code and OkHttp Ktor engine
│   │   ├── iosMain/                    #iOS-specific code (MainViewController.kt) and Darwin Ktor engine
│   │   ├── commonTest/                 #Shared unit tests
│   │   ├── androidHostTest/            #Android host unit tests
│   │   └── iosTest/                    #iOS unit tests
│   └── build.gradle.kts
├── gradle/
│   └── libs.versions.toml              #Centralized dependency versions
├── build.gradle.kts
├── gradle.properties
├── gradlew                             #Gradle wrapper script (macOS / Linux)
├── gradlew.bat                         #Gradle wrapper script (Windows)
├── settings.gradle.kts
└── README.md
```

## Where Things Go & Next Steps
- Shared UI & business logic: Put cross-platform code in `shared/src/commonMain/kotlin/com/gaintrain/`. 
- Platform-specific code: Put Android-only implementations in `androidMain` and iOS-only implementations in `iosMain`. 
- Core vs. features: Put shared networking, security, design system, DI, and common models in `core/`, and create `feature/<feature_name>/` packages as individual features are implemented. 
- Starting a feature: Read `../../docs/kmp-architecture.md` for layer structure (presentation, domain, data) and naming conventions, use fake repositories during independent UI work. 

## Running the Apps
Use the run configurations in your IDE toolbar, or run from a terminal inside frontend/GainTrain:
- Android app (macOS / Linux): `./gradlew :androidApp:assembleDebug`
- Android app (Windows): `gradlew.bat :androidApp:assembleDebug` 
- iOS app (macOS): open `iosApp/iosApp.xcodeproj` in Xcode and run on an iOS Simulator. 

## Running Tests
Use the run gutter in your IDE, or run from a terminal inside frontend/GainTrain (use `gradlew.bat` on Windows):
- Android tests: `./gradlew :shared:testAndroidHostTest`
- iOS tests (macOS): `./gradlew :shared:iosSimulatorArm64Test`