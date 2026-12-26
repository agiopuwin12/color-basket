# Color Basket — GitHub Pages / Installable Browser Game

This package contains the latest Color Basket game, its app icon, and the files needed to make it an installable Progressive Web App (PWA).

## Upload to GitHub

1. Create a new GitHub repository, for example `color-basket`.
2. Extract this ZIP file.
3. Upload **the contents inside** the `color-basket-pwa` folder to the repository's main/root folder. `index.html` must be at the repository root.
4. In the repository, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/(root)`, then save.
7. Wait for GitHub Pages to publish the site. Open the published HTTPS address.

## Install on Android Chrome

1. Open the published GitHub Pages HTTPS address in Chrome.
2. Let the game page finish loading.
3. Open Chrome's three-dot menu.
4. Tap **Install app** or **Add to Home screen** (the wording can vary).
5. Confirm. The Color Basket icon should appear on your phone's home screen.

## Package contents

- `index.html` — the game.
- `manifest.webmanifest` — app name, icon, display mode and launch settings.
- `service-worker.js` — caches the game so it can reopen offline after its first successful load.
- `icons/icon-192.png` and `icons/icon-512.png` — app icons.

The browser install option requires the game to be hosted over HTTPS (GitHub Pages provides HTTPS). Sound in Chrome may still require a first tap because of Android browser audio autoplay restrictions.
