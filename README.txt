# Operation: Short Sleeves (Android)

## What it does
- Daily protein (starting target 170 g), water (starting target 3 L), creatine and workout tracking.
- Strength log for exercise, weight, sets, reps and notes.
- History dashboard and JSON/CSV export.
- Saves data in the browser on this device.

## Install on Android
This is a Progressive Web App. For the install prompt and offline support, it must be served from an HTTPS website (or localhost). A simple route:

1. Create a free GitHub account if you do not already have one.
2. Create a new public repository named `short-sleeves`.
3. Upload all files in this folder to the repository's root (index.html, manifest.webmanifest, sw.js, and both icon PNGs).
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then Save.
6. Wait for GitHub Pages to publish. Open the published HTTPS address in Chrome on your Android.
7. In Chrome, tap **⋮ → Add to Home screen** or **Install app**.

## Data and backup
Records are stored locally in Chrome on the phone. They are not automatically synced to another device. In the History tab, use **Export backup (JSON)** regularly. Keep that file somewhere safe. Use Import backup to restore it.

## Notes
- You can change the 170 g and 3 L targets in index.html if you later choose different goals.
- This is a personal tracker, not medical advice. Adjust hydration and nutrition targets to your needs.
