# Ensemble — Wardrobe

An offline-first, installable Progressive Web App. Scan the clothes you own, get every outfit
they already make, and teach an on-device model your taste (LinUCB contextual bandit, warm-started
from classic menswear rules). All data stays on your device (photos in IndexedDB, tags in localStorage).

Static site — no build step. `index.html` is the whole app; `sw.js` is the service worker;
`manifest.webmanifest` + `icons/` make it installable; `vercel.json` sets cache headers.

## Deploy to Vercel
- **From GitHub:** import this repo at https://vercel.com/new (framework preset: **Other**, no build command). ~30s.
- **From this folder:** `npx vercel --prod` (logs in via browser the first time).

## Install on iPhone
Open the deployed URL in Safari → Share → **Add to Home Screen**. It opens full-screen and works offline.
