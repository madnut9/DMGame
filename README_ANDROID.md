# DM Game — Android WebView APK Project

This project wraps a mobile-friendly HTML5/JS port of `dm_game` inside a lightweight, zero-dependency Android WebView app.

## What's Included
- `app/src/main/assets/www/index.html` — complete offline game with bundled `floor_1.json`, `floor_2.json`, procedural Floor 3+ (including the Ash Warden boss), all 4 class profiles (`Warrior`, `Rogue`, `Mage`, `Cleric`), spellbook modal, touch controls, command input bar, and `localStorage` save/load.
- `app/src/main/java/com/dmgame/app/MainActivity.java` — full-screen dark WebView activity with JS + DOM storage enabled.

## Quick Preview (No Android Build Needed)
Open `app/src/main/assets/www/index.html` directly in any browser on your Mac.

## Build the Debug APK
From `android_webview/`:

### Option A: Android Studio (Recommended)
1. Open `/Users/lawrencej.born/dm_gamew/android_webview` in Android Studio.
2. Let Gradle sync (it downloads Gradle & AGP automatically).
3. Click **Build → Build Bundle(s) / APK(s) → Build APK(s)**.
4. The APK will be generated at:
   `app/build/outputs/apk/debug/app-debug.apk`

### Option B: Command Line (requires JDK 17+, Gradle, and Android SDK)
```bash
export ANDROID_HOME="$HOME/Library/Android/sdk"
cd /Users/lawrencej.born/dm_gamew/android_webview
gradle assembleDebug
adb install -r app/build/outputs/apk/debug/app-debug.apk
```
