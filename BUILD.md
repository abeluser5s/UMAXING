# Building UMAXXING

Status: not yet compiled. The Gradle Wrapper scripts and JAR are not included.

## Requirements
- Android Studio Ladybug (2024.2.1) or later
- JDK 17 (Settings > Build, Execution, Deployment > Build Tools > Gradle > Gradle JDK)
- Android SDK Platform 35
- Internet access for the first sync

## Steps
1. Open this folder in Android Studio and let Gradle sync.
2. In the Gradle tool window, choose "Execute Gradle Task" and run:
   `gradle wrapper --gradle-version 8.9`
   This creates gradlew, gradlew.bat and gradle/wrapper/gradle-wrapper.jar.
3. Build from the Terminal:
   - macOS/Linux: `./gradlew assembleDebug`
   - Windows: `.\gradlew.bat assembleDebug`

APK: app/build/outputs/apk/debug/app-debug.apk
