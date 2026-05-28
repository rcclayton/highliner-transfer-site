# Highliner Transfer — landing site

Public landing page and download host for **Highliner Transfer**, a native macOS utility for transferring media from iPhone, camera cards, USB drives, and external SSDs to a Mac or mounted NAS.

- **Planned live site:** `https://rcclayton.github.io/highliner-transfer-site/`
- **Planned latest release:** `https://github.com/rcclayton/highliner-transfer-site/releases/latest`
- **Current app version:** `v0.2`
- **App source code:** private (`rcclayton/MacApp_CopyingFiles`)

## What's in this repo

| File | Purpose |
|---|---|
| `index.html` | The one-page landing site. |
| `styles.css` | All styling. Hand-written, no framework or build step. |
| `assets/app-icon.png` | Highliner app icon concept used in the hero. |
| `assets/wordmark.png` | Highliner wordmark used in the footer. |
| `assets/dmg-background.png` | DMG background concept kept with the site assets. |
| `README.md` | This file. |

## Public site, private app

This repo can be public for GitHub Pages while the app source stays private.
Only the landing page assets and release DMG live here.

The download button currently points at:

```text
https://github.com/rcclayton/highliner-transfer-site/releases/latest/download/Highliner-Transfer.dmg
```

When a new app build ships:

1. Build and notarize the DMG from the private app repo.
2. Attach the DMG to a public release in this site repo.
3. Name the release asset `Highliner-Transfer.dmg`, or update the link in `index.html`.
4. Commit and push any copy/version changes.

For the current v0.2 release, the site expects the public release asset to be:

```text
Highliner-Transfer.dmg
```

## GitHub Pages setup

After the repo is on GitHub:

1. Open the repo on GitHub.
2. Go to **Settings → Pages**.
3. Set **Source** to **Deploy from a branch**.
4. Choose `main` and `/ (root)`.
5. Save.

GitHub Pages should publish at:

```text
https://rcclayton.github.io/highliner-transfer-site/
```

## Local preview

```bash
cd highliner-transfer-site
python3 -m http.server 8080
```

Then open:

```text
http://localhost:8080
```

No build step. Edit, refresh.
