# YUSUF AI: build and install

## Build the APK
**Android Studio:** Open this folder, wait for sync, then Build > Build APK(s).
The APK is in app/build/outputs/apk/debug/app-debug.apk

**Without a computer (GitHub):** create a private repository, upload these files
(including the .github folder), open Actions > Build APK > Run workflow,
then download the YUSUF-AI-apk artifact and unzip it.

## Install (both phones)
1. Open the APK and allow "Install unknown apps".
2. Allow Microphone and Contacts.
3. Install/update "Speech Recognition & Synthesis by Google"; download Urdu voice data.
4. Settings (in app): enter API URL, model name and API key (any OpenAI-compatible service).
5. Settings > Allow message reading. On Android 13+, if it is greyed out:
   phone Settings > Apps > YUSUF AI > menu > Allow restricted settings.

## Android limits
- "Hi Yusuf" works only while the app is open and on screen. The recognizer may beep.
- Messages are read only from notifications received while access is on; chat history is not accessible.
- Messages open in your SMS app with the draft filled in; you press Send. WhatsApp replies are not auto-sent.
- Calls open in the dialer; you press Call.
- Reminders are set as clock alarms (time only, next occurrence).
- Recent notification text is sent to your AI provider only for message-related requests.
- The API key is stored in the app's private storage. Do not share a configured phone or build.
