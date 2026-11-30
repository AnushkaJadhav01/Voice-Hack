# Hisaab Gawah (Wage Witness)
Voice-first wage record for migrant daily-wage workers in India. The worker speaks the wage promise, the app reads it back, the contractor confirms by voice, and the worker can later ask "Mera kitna baaki hai?" and hear the exact balance.

## Run
    docker compose up --build
Open http://localhost:8080 in **Chrome** (speech recognition needs Chrome/Edge and an internet connection; localhost allows the microphone). No .env or keys needed.

## Try in 60 seconds
1. Tap the big mic and say: "Aaj se Pune site par Ramesh thekedar ke saath kaam shuru. Saat sau dihadi, do hazaar peshgi."
2. Say "haan" to the read-back. Tap "Thekedar ki pushti" and the contractor says "haan".
3. Tap "Aaj kaam par tha" (or say it). Say "Mera kitna baaki hai?"
4. No mic? Turn on Demo mode: tappable sample commands and a sample worker with 22 days.

## How it works
- Speech in: browser Web Speech API (hi-IN, en-IN, mr-IN).
- Parsing: plain JavaScript understands Hindi number words (saat sau, do hazaar, dedh, dhai) in Roman and Devanagari.
- Safety: every figure is read back and needs "haan" before saving. All money maths is plain code, never an AI model.
- Data: browser localStorage, no login, works offline except speech recognition.

## Dependencies and risks
Web Speech API (free, Chrome, needs internet, quality varies by dialect). Planned upgrade: self-hosted open Indic ASR for offline use. Not legal proof: a dated record to support a complaint.
