# RetroStereo Android app trial

This is an installable Progressive Web App package. On Android, its Listen buttons open the official RetroStereo station page: https://retrostereo.radio12345.com/ . On desktop, the existing in-page player remains available.

## Install on Android

1. Upload the files in this folder to a web host that serves HTTPS. Keep `index.html`, `manifest.webmanifest`, `sw.js`, and the icon PNGs together.
2. Open the hosted `index.html` in Chrome on Android.
3. Open Chrome's menu and choose **Install app** or **Add to Home screen**.

A downloaded HTML file cannot be installed as a PWA directly. The official station page is the audio destination for Android; the rest of the RetroStereo page is the app shell.