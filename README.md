# GORKHA-WARRIORS
3D Nepali Battle Royale Android Game

## Browser prototype

Open `index.html` through a local web server:

```sh
python3 -m http.server 4173
```

Then visit `http://localhost:4173`. Three.js is bundled locally, so the game does not require a CDN or internet connection.

## Android APK

The Capacitor Android project is in `android/`.

Prerequisites:

- Android Studio or an Android SDK
- JDK 21 or newer

Build the debug APK:

```sh
npm install
npm run apk:debug
```

The output is written to `android/app/build/outputs/apk/debug/app-debug.apk`.

GitHub Actions also builds `gorkha-warriors-debug-apk` as an artifact on pushes to `main` or `fluffy-tribble`, and can be started manually from the Actions tab.

Open the Android project in Android Studio:

```sh
npm run android:open
```
