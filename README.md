# MedNote Studio — first functional prototype

This installable local-first web app includes:

- French or English browser dictation where supported
- audio recording for review during the current session
- general, spasticity, ENMG, MSK procedure and neuromuscular profiles
- local custom templates
- French, English or bilingual structured output
- local draft storage, copy and text export
- optional OpenAI-compatible AI endpoint for ChatGPT-like rewriting
- offline PWA installation

## Run locally

```bash
cd mednote_studio
python3 -m http.server 8080
```

Open `http://localhost:8080`. Do not open the HTML file directly, because microphone access and PWA installation require HTTP or HTTPS.

## Install

- **iPhone:** open the hosted app in Safari, tap Share, then **Add to Home Screen**.
- **Windows/macOS:** open it in Chrome or Edge and select **Install app**. Safari on macOS can add compatible web apps to the Dock.

## AI organization

The built-in organizer works locally and sorts sentences into clinical sections. It does not provide true semantic translation.

For ChatGPT-like organization, open **Settings** and enter an OpenAI-compatible `/v1/chat/completions` endpoint, model name and optional key. The app sends the transcript only when **Organize note** is pressed.

## Current limits

- Browser speech recognition support varies, especially on iPhone.
- The prototype does not yet include local Whisper.
- A PWA cannot insert text at the active cursor inside another desktop application.
- iPhone cannot provide the same system-wide shortcut behavior as Windows/macOS.

A future Tauri native wrapper can add whisper.cpp/WhisperKit, encrypted SQLite, desktop global shortcuts, active-cursor insertion and secure synchronization.

## Clinical safety

This is a development prototype, not a certified medical record system. Do not use identifiable patient information until authentication, encryption, approved hosting, retention policies, auditing, privacy assessment, backups and security testing are implemented. Always verify laterality, medication names, doses, measurements and conclusions.
