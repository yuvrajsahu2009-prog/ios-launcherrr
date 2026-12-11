# Glass Home

A native Android home screen inspired by the current iOS 27 Home Screen, with Liquid Glass surfaces, soft rounded app icons, wallpaper palettes, and a spacious layout. This is an independent Android launcher and is not affiliated with Apple.

## Included

- Android Home role support and a guided default launcher prompt
- Installed app discovery, launch, search, and a swipe-up App Library
- Four-app dock and long-press app pinning
- Home screen widget selection and hosting
- Four built-in gradient wallpapers plus Android's system wallpaper picker
- GitHub Actions workflow that builds and uploads a debug APK

## Build an APK on GitHub

Push this folder to a GitHub repository. The workflow runs on pushes to `main`/`master`; you can also run it from **Actions → Build Android APK → Run workflow**. Download **glass-home-debug-apk** from the completed run's artifacts.

The installed app is called **Glass Home**. Open it once and make it the default Home app in Settings when prompted.

## Local build

With Android SDK, JDK 17, and Gradle 8.9 installed, run `gradle assembleDebug`. The APK is written to `app/build/outputs/apk/debug/app-debug.apk`.
