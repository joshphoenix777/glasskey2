# GLASSKEY — Liquid Glass Android Keyboard

A native Android keyboard using Kotlin and Android's `InputMethodService`.

## Build it (easiest Windows method)

1. Install Android Studio and, from **Tools > SDK Manager**, install **Android SDK Platform 36** and **Android SDK Build-Tools**.
2. Extract this project ZIP.
3. Double-click `build_apk.bat` in the extracted `GLASSKEY` folder. It downloads Gradle 8.13 if needed and runs `assembleDebug` without requiring the Android Studio Build menu.
4. The APK is created at `app/build/outputs/apk/debug/app-debug.apk`.

You can also open this folder in Android Studio and use **File > Sync Project with Gradle Files**, then **Build > Build APK(s)**.

## Install and enable

1. Copy `app-debug.apk` to your Android phone and install it.
2. Open GLASSKEY.
3. Tap **Open keyboard settings** and enable GLASSKEY.
4. Return to GLASSKEY and tap **Choose GLASSKEY**. Select it in Android's keyboard picker.
5. Open a text field to test it.

## Privacy

The app has no `INTERNET` permission, analytics, remote service, keystroke logging, or typing-history storage. Text is committed directly to the focused field through Android's input-method API. This keyboard includes basic letter, symbol, emoji, shift, delete, space, and enter input.
