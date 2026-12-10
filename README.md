# hopecore

A small, bright app for steadier days: a one-click dose of hope, box breathing, 5-4-3-2-1 grounding, daily check-ins, small wins, habits, a focus timer, and a letter to your future self.

- **Private:** everything is stored on your device. No accounts, no trackers, no network calls.
- **Offline:** the app is a single HTML page bundled in an Android WebView, so it runs without a connection.

## Layout

| Path | What it is |
| --- | --- |
| `index.html` | The app as a single web page. Open it in any browser. |
| `android/` | Android project (WebView wrapper, Gradle, Java). |
| `android/app/src/main/assets/index.html` | Copy of the app that ships inside the APK. |
| `website/` | Landing page with screenshots (`website/shots/`). |

## Run the web app

Open `index.html` in a browser.

## Build the Android app

Requires JDK 17 and the Android SDK (platform 36, build-tools).

1. Create `android/local.properties` with `sdk.dir=/path/to/Android/Sdk`.
2. Keep `android/app/src/main/assets/index.html` in sync with `index.html`.
3. From `android/`, run `./gradlew assembleRelease`.

The APK is written to `android/app/build/outputs/apk/release/`. It is signed with the debug key, so it is meant for sideloading, not the Play Store.

## Releases

Prebuilt APKs are attached to the GitHub Releases page.
