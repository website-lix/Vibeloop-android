# VibeLoop for Android

VibeLoop is a native Android app for meeting people through shared interests. It includes stranger discovery, chat, voice calls, friend and group features, and multiplayer games.

## Download and install

Download the APK from [the latest release](https://github.com/website-lix/Vibeloop-android/releases/latest), or download the `VibeLoop-Android-APK` artifact ZIP from a successful GitHub Actions run and extract `VibeLoop.apk`. On Android, open the APK in your browser's download list or file manager and allow installation from that source if prompted.

These are debug-signed APKs for direct installation and testing; they are not Google Play releases.

## Build and publish

The GitHub Actions workflow builds an APK when code is pushed to `main` or when manually started. Builds are available as ZIP artifacts, which can be downloaded from the workflow run in a browser. To publish an APK as a public release, first configure the stable signing key below, then push a version tag such as:

```sh
git tag v1.0.0
git push origin v1.0.0
```

The release will include `VibeLoop.apk`. Without a stable signing key, Actions can still build a temporary debug APK artifact, but it will not be published as a Release and cannot be reliably updated by a later APK.

### Configure Google Sign-In for CI builds

For consistent updates and Firebase Google Sign-In, CI must use the same signing key for every APK. Generate a debug keystore once and keep it private and backed up:

```sh
keytool -genkeypair -v \
  -keystore debug.keystore \
  -storepass android \
  -alias androiddebugkey \
  -keypass android \
  -keyalg RSA \
  -keysize 2048 \
  -validity 10000 \
  -dname "CN=Android Debug,O=Android,C=US"
```

Add the key's SHA-1 fingerprint to the Firebase Android app (`com.aistudio.vibeloop.pcqkbf`) in **Project settings → Your apps → SHA certificate fingerprints**. Find it with:

```sh
keytool -list -v -keystore debug.keystore -storepass android -alias androiddebugkey
```

Then set the repository Actions secret `ANDROID_DEBUG_KEYSTORE_BASE64` to the one-line Base64 encoding of this keystore (`base64 < debug.keystore | tr -d '\n'`). Never commit the keystore or its Base64 contents. If Firebase provides an updated `google-services.json` after registering the fingerprint, replace `app/google-services.json` inside `remix-vibeloop.zip`.

## Build locally

Open `remix-vibeloop.zip` in Android Studio and let Gradle sync. The app uses Firebase for authentication and data, so its Firebase project must be configured and available for sign-in and stranger discovery to work.
