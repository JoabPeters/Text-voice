# TextVoice

TextVoice is a free-first, browser-based text-to-speech and speech-to-text app.

## Stack
- GitHub Pages for static hosting
- Firebase Authentication (email/password and Google)
- Cloud Firestore for per-user saved history
- Browser SpeechSynthesis for text-to-speech
- Browser SpeechRecognition where supported

## Setup
1. In Firebase Authentication, enable Email/Password and Google providers.
2. Add the deployed GitHub Pages hostname under Authentication > Settings > Authorized domains.
3. Create a Cloud Firestore database.
4. Publish the rules from `firestore.rules`.
5. In GitHub, enable Pages: Settings > Pages > Deploy from a branch > main > /(root).

The Firebase web config in index.html is a public client configuration. Do not add service-account keys or private credentials to this repository.

## Current limitations
- Speech recognition support varies by browser and language; some implementations use online recognition.
- Browser speech synthesis reads using installed device voices and does not export MP3.
- Uploaded audio transcription and cloud audio-file storage are not included yet.
- Firebase Spark usage quotas apply. No paid APIs are required by this repository's current features.
