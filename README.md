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

### Configure Google Sign-In for CI builds

CI must use the same signing key for every APK. Generate a debug keystore once and keep it private and backed up:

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
