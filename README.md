# RupeeFlow Pro — Salary, EMI & Daily Spend Tracker (PWA)

**RupeeFlow Pro** is an offline-first Progressive Web App (PWA) packaged for **GitHub Pages** and **PWABuilder** (Android APK / Play Store TWA).

## Folder Structure
```text
rupeeflow-pro-pwa/
├── index.html                  # Complete app UI, cashflow engine, nightly reminder & Gmail parser
├── manifest.json               # W3C Web App Manifest (icons, maskable icon, screenshots, shortcuts)
├── sw.js                       # Offline-first Service Worker (relative scope for GitHub Pages)
├── .nojekyll                   # Disables Jekyll processing on GitHub Pages
├── README.md                   # Deployment guide for GitHub & PWABuilder
└── icons/
    ├── icon-192.png            # Standard 192x192 app icon
    ├── icon-512.png            # Standard 512x512 splash & store icon
    ├── icon-maskable-512.png   # Adaptive maskable icon for Android launchers
    ├── screenshot-mobile.png   # Narrow mobile screenshot for rich install UI
    └── screenshot-desktop.png  # Wide desktop screenshot
```

---

## Step 1: Upload to GitHub & Enable GitHub Pages
1. Create a new public repository on GitHub (e.g., `rupeeflow-pro`).
2. Extract this ZIP and upload **all files and the `icons/` folder** directly to the root of your repository.
3. Go to **Settings → Pages** in your repository:
   - Under **Source**, select **Deploy from a branch**.
   - Choose **`main`** branch and **`/ (root)`** folder, then click **Save**.
4. Wait ~1 minute for GitHub Pages to publish your HTTPS URL:
   `https://<your-username>.github.io/rupeeflow-pro/`

---

## Step 2: Package into an Android APK using PWABuilder
1. Open [pwabuilder.com](https://www.pwabuilder.com/).
2. Paste your live GitHub Pages URL (`https://<your-username>.github.io/rupeeflow-pro/`) and click **Start**.
3. Verify your Manifest & Service Worker scores (all icons, maskable icon, screenshots, and offline caching are pre-configured).
4. Click **Package for Stores → Android** → **Generate Package** to download your signed `.apk` / `.aab` bundle.
