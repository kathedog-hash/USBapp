# USB Vault.

A private, password-locked media vault that runs in your phone browser and works offline once installed. Files are encrypted on the device and never uploaded.

## Put it on GitHub Pages (from your phone)
1. Make a free account at github.com and create a **public** repository named `usb-vault`.
2. Unzip this folder, then in the repository tap **Add file > Upload files** and upload every file (`index.html`, `sw.js`, `manifest.webmanifest`, both icons, this README). Tap **Commit changes**.
3. Go to **Settings > Pages**. Under Branch choose `main` and `/ (root)`, then Save.
4. After a minute your app is at `https://YOUR-USERNAME.github.io/usb-vault/`.
5. Open it in Chrome or Brave while online, then use the menu > **Install app** (or Add to Home screen). Open it once more so it can save itself for offline use.

## Notes
- The vault on GitHub Pages is separate from any vault you made elsewhere. It starts empty.
- Updating: upload a new `index.html`, and change `usbvault-v1` in `sw.js` to `usbvault-v2` so phones pick up the change.
- Clearing the browser's site data deletes the vault. Keep your original files.
- Converting downloaded MPEG-TS videos uses mux.js, loaded from jsDelivr and cached by the service worker after the first visit.
