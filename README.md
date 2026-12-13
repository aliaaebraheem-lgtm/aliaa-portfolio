# العلياء بورتفوليو

Personal dental clinical portfolio (single user), responsive for mobile and desktop.

## Files
- `index.html` — application
- `manifest.webmanifest` — installable PWA metadata
- `sw.js` — offline app-shell cache
- `icon.png`, `icon.svg` — app icons
- `aliaa-logo.png` — clinic logo

## Publish with GitHub Pages
1. Create a **private** GitHub repository named `aliaa-portfolio` (recommended while the app is a prototype).
2. Upload the contents of this folder to the repository root. Make sure `index.html` is at the root, not inside another folder.
3. In GitHub, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch `main`, folder `/ (root)`, then Save.
6. Wait for GitHub Pages to publish and open the URL shown in Settings → Pages.
7. On Android Chrome, open that HTTPS URL → menu ⋮ → **Add to Home screen** (or **Install app**, if shown).

## Important data migration note
The current prototype stores cases and photos in the browser's local IndexedDB. Data saved while opening the app as a local file is separate from data saved on the GitHub Pages website. Before switching, export a JSON backup from the old copy, open the published website, and use its Import/Restore function. Verify that the cases and photos are present before removing the old copy.

## Privacy and clinical safety
GitHub Pages hosts the application files; it does **not** provide private cloud storage for case records. The current app does not have account authentication, encrypted record storage, or cloud synchronization. Browser data remains on the device/profile and may be lost if site data is cleared or the device is lost. Do not enter identifiable patient information or use this as the sole clinical record until authentication, encryption, secure backup/sync, consent and de-identification workflows, and applicable legal review are implemented. Keep this repository private during development. Note that a private repository does not make a GitHub Pages site a secure patient-record backend.

Clinical template fields are documentation prompts, not clinical recommendations or treatment guidance.
