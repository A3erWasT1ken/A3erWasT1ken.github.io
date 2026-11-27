# Morse Trainer PWA

A mobile-first Morse code practice app with separate Decode and Encode modes.

## Included
- Letter, word, and sentence practice in both modes
- Morse audio playback with adjustable speed (5–25 WPM)
- Answer checking, feedback, and session statistics
- Touch-friendly dot, dash, letter-gap, and word-gap controls
- PWA manifest, app icons, and offline service worker

## Run locally
Open `index.html` in a browser to use the practice app. Audio playback requires a browser that supports the Web Audio API.

## Install on iPhone / iPad
For a Home Screen web app with offline caching, upload the contents of this folder to an HTTPS host (for example, GitHub Pages or Netlify). Then:
1. Open the deployed site in **Safari**.
2. Tap **Share**.
3. Choose **Add to Home Screen**.
4. Confirm the name and tap **Add**.

The browser's service worker and manifest require HTTPS (or localhost). Opening the HTML directly from the Files app will let you test the page, but will not provide the full installable/offline PWA experience.
