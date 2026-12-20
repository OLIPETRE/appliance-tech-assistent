AI Appliance Tech Assistant — PWA starter

CONTENTS
- index.html: the app
- manifest.webmanifest: installable app metadata
- service-worker.js: caches the app shell after the first visit
- icons/: app icons

DEPLOYMENT
Upload the CONTENTS of this folder to a static web host with HTTPS. For example:
1. Create a free GitHub account and a new public repository.
2. Upload index.html, manifest.webmanifest, service-worker.js and the icons folder to the repository root.
3. In repository Settings > Pages, choose Deploy from a branch, select main and /(root), then Save.
4. Wait for GitHub Pages to publish and open the HTTPS website URL.

IPHONE INSTALL
1. Open the published HTTPS website in Safari.
2. Tap Share.
3. Choose Add to Home Screen.
4. Keep Open as Web App enabled if shown, then tap Add.

IMPORTANT LIMITATIONS
- The app's saved repair notes use browser local storage. They remain on that device/browser and do not sync to your computer or another phone.
- Photo previews are temporary and are not uploaded or saved in repair history.
- Parts searches open external search pages; there is no live catalog or inventory integration yet.
- Failure ratings are manually assessed evidence summaries, not statistically measured failure rates.
- Do not store customer personal information in this prototype.
- The app shell can open offline after a successful first visit, but external searches require internet access.
