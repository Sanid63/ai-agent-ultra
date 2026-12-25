# Bangla AI Agent Ultra

Mobile-first Bangla (bn-BD) AI voice assistant & app control PWA.

## Features
- Bangla voice input/output (Web Speech API, bn-BD) with text fallback
- App hub: YouTube search, WhatsApp, Facebook, TikTok, dialer, SMS, Maps, Google Search
- Live Dhaka time/date (Asia/Dhaka), calculator, notes/reminders in localStorage
- Gemini settings: paste your own Gemini API key (stored only in localStorage), model `gemini-2.0-flash`
- PWA: manifest.json + sw.js — Add to Home Screen on Android Chrome

## Run / Deploy
Serve this folder over HTTPS (Vercel, Replit, GitHub Pages). HTTPS is required for microphone in Android Chrome.
Open the URL in Chrome → Allow microphone → ⋮ menu → Add to Home screen → open app → Settings → paste Gemini API key → Save.

Never commit your API key to this repo.
