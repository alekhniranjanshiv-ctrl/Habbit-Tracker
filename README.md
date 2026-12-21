# Habit Tracker

Track habits you want to reduce or build. Exact-time graph, future prediction, money saved, encouragement. Data stays on your device and the app works offline.

## Publish on GitHub Pages (installable app)
1. Create a new public repository on github.com.
2. Upload all 6 files: index.html, manifest.webmanifest, sw.js, icon-192.png, icon-512.png, README.md.
3. Settings > Pages > Source: "Deploy from a branch", Branch: main, folder: / (root). Save.
4. After about a minute, open https://YOUR-USERNAME.github.io/YOUR-REPO/ in Chrome.
5. Chrome menu (three dots) > "Add to Home screen" / "Install app".

## Updating
Replace index.html, then change VERSION in sw.js (for example habit-tracker-v2) so installed copies refresh.

## Testing
Open the app with ?test at the end of the address to show a "Skip wait" button on the 30-second pause.
