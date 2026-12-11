# TextVoice

TextVoice is a free-first speech utility with text-to-speech, speech-to-text and private cloud history.

## Web app
https://joabpeters.github.io/Text-voice/

## Android test APK
The Android package is built with Capacitor and GitHub Actions. To create a shareable APK release:
1. Open the repository's **Actions** tab.
2. Select **Build TextVoice Android APK**.
3. Choose **Run workflow** on the main branch.
4. When the workflow succeeds, open the release created by the workflow and download the APK.

The APK is currently a debug-signed test build. Android may ask the installer to allow installation from the app used to download it. Test the APK before sharing it widely.

## Stack
- GitHub Pages for static web hosting
- Capacitor Android wrapper for the installable Android package
- Firebase Authentication (email/password and Google)
- Cloud Firestore for per-user saved history
- Browser SpeechSynthesis for text-to-speech
- Browser SpeechRecognition where supported

## Firebase setup
1. Enable Email/Password and Google providers in Firebase Authentication.
2. Add the deployed GitHub Pages hostname under Authentication > Settings > Authorized domains.
3. Create a Cloud Firestore database.
4. Publish the rules from `firestore.rules`.

The Firebase web config in index.html is a public client configuration. Never add service-account keys, private credentials or signing keystores to this repository.

## Current limitations
- Speech recognition support varies by Android WebView, browser and language. Test microphone recognition on the target device.
- Browser speech synthesis uses voices available on the device and does not export MP3.
- Uploaded audio transcription and cloud audio-file storage are not included.
- Firebase Spark usage quotas apply.
