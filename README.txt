ROCK TUMBLER TRACKER — INSTALLABLE WEB APP PACKAGE

This package is prepared as a Progressive Web App (PWA).

IMPORTANT:
- A PWA must be served from an HTTPS website (or localhost) to install and use its service worker.
- Opening index.html directly from Downloads will not enable installation/offline caching.
- The app data remains in the browser's local storage on the phone. The hosting website serves the app files; it does not receive your tumbles or machine data.
- Your existing file:// browser storage may not carry over to the HTTPS website. Export a JSON backup from the current V4 app, then restore it after opening the hosted PWA.

FILES:
- index.html: tracker app
- manifest.webmanifest: install metadata
- service-worker.js: offline app shell cache
- icon.svg, icon-192.png, icon-512.png: home screen/app icons

NEXT STEP:
Upload the CONTENTS of this folder to an HTTPS static host (for example GitHub Pages or Cloudflare Pages). Then open the HTTPS URL in Chrome on Android, choose Chrome menu > Install app (or Add to Home screen), and follow the prompt.

Keep exporting JSON backups periodically. Clearing Chrome site data can erase local app data.
