# GOOGLE Assistant (Android starter project)

This is a starter Android Studio project for a personal voice assistant using the wake phrase **“Hello Google”**.

## Included in this prototype
- Android app named `GOOGLE Assistant` (not affiliated with Google).
- Microphone permission request.
- Persistent foreground notification while listening.
- Speech recognition loop that looks for “Hello Google”.
- Text-to-speech replies.
- Example commands: open YouTube, open Chrome, open Settings, tell the time, stop listening.

## Important limitations
- This is a starter prototype, not a finished unrestricted phone-control assistant.
- Android does not guarantee continuous third-party wake-word listening. Battery optimization, microphone rules, manufacturer restrictions, and Android version can stop or interrupt listening.
- The Android speech recognition service may use the internet. Offline recognition depends on whether the device's installed recognition provider supports downloaded on-device language models.
- “Hey Google” / “Hello Google” are associated with Google's products. This app is an independent personal project and is not an official Google app or service.
- Android restricts changing protected settings, reading notifications, sending messages, and controlling other apps. Each capability needs the appropriate user-granted permission, supported API, and sometimes a confirmation.
- The starter intentionally does not include hidden monitoring, accessibility abuse, or silent message/call actions.

## Build an APK
1. Install Android Studio on a computer.
2. Open this project folder in Android Studio.
3. Allow Gradle sync to finish.
4. Connect an Android phone and enable Developer options > USB debugging, or use an emulator.
5. Select Build > Build Bundle(s) / APK(s) > Build APK(s).
6. Android Studio will show the generated APK location. Usually: `app/build/outputs/apk/debug/app-debug.apk`.
7. Transfer the APK to your phone and install it. You may need to allow installation from that source.

## First run
1. Open GOOGLE Assistant.
2. Grant microphone permission (and notification permission if requested).
3. Tap “Start listening for Hello Google”.
4. Keep the service notification visible.
5. Say “Hello Google”, wait for the spoken prompt, then say one of the supported demo commands.

## Test commands
- “Hello Google” then “open YouTube”
- “Hello Google” then “open Chrome”
- “Hello Google” then “open Settings”
- “Hello Google” then “what time is it”
- “Hello Google” then “stop listening”

## Next development steps
- Replace general speech-recognition wake phrase detection with a dedicated on-device wake-word engine.
- Add a user-configured online AI backend (never embed private API keys in the APK).
- Add a local on-device language model if the phone has sufficient storage/RAM.
- Add explicit, permission-based integrations for calls, SMS, notifications, and supported system settings.
