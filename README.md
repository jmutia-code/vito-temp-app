# Vito Temp App

An offline-ready Progressive Web App (PWA) that checks the outdoor temperature in the Philippines and alerts you whether to **turn on the Air Conditioner** (≥ 29°C) or **keep the AC off with the Air Purifier running** (< 29°C) for baby Vito.

## Required Files in Your GitHub Repository
Make sure all **7 files** are in the root folder of your repository:

1. `index.html` — The main app
2. `manifest.json` — Makes the app installable on your phone's home screen
3. `sw.js` — Enables offline caching
4. `README.md` — This guide
5. `vito_logo.png` — App logo & icon
6. `hot_vito.png` — Background image for hot weather (≥ 29°C)
7. `cool_vito.png` — Background image for cool weather (< 29°C)

## How to Deploy to GitHub Pages

1. **Create a new repository** on [GitHub](https://github.com/new) (for example: `vito-temp-app`). Set it to **Public**.
2. Click **Add file → Upload files**.
3. Drag and drop all **7 files** listed above into the upload area.
4. Scroll down and click **Commit changes**.
5. Go to **Settings → Pages** (in the left sidebar).
6. Under **Build and deployment → Branch**, select **`main`** and folder **`/ (root)`**, then click **Save**.
7. Wait 1–2 minutes and refresh the page. Your live app URL will appear at the top (e.g., `https://YOUR-USERNAME.github.io/vito-temp-app/`).

## Install on Your Phone
- **Android (Chrome):** Open the link → tap the menu (⋮) → **Add to Home screen / Install app**.
- **iPhone (Safari):** Open the link → tap **Share** → **Add to Home Screen**.