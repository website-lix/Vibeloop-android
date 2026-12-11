# VibeLoop for Android

VibeLoop is a native Android app for meeting people through shared interests. It includes stranger discovery, chat, voice calls, friend and group features, and multiplayer games.

## Download and install

Download the APK from [the latest release](https://github.com/website-lix/Vibeloop-android/releases/latest). On Android, open the downloaded APK and allow installation from your browser or file manager if prompted.

These are debug-signed APKs for direct installation and testing; they are not Google Play releases.

## Build and publish

The GitHub Actions workflow builds an APK when code is pushed to `main`, when manually started, or when a version tag is pushed. Builds are available as workflow artifacts. To publish an APK as a public release, push a tag such as:

```sh
git tag v1.0.0
git push origin v1.0.0
```

The release will include `app-debug.apk`.

## Build locally

Open `remix-vibeloop.zip` in Android Studio and let Gradle sync. The app uses Firebase for authentication and data, so its Firebase project must be configured and available for sign-in and stranger discovery to work.
