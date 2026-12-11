# My Personal Space

A dark minimalist personal website starter.

## Run it
Open `index.html` in a browser. No build tools are required.

## Personalize before publishing
Open `index.html` and find these values near the start of the JavaScript:
- `LINKTREE_URL`: replace `https://linktr.ee/` with your own Linktree profile.
- `SECRET_PASSPHRASE`: change `moonlight` to your own passphrase.

## Notes
- Diary entries, memory photos, and the secret note are stored in the browser's localStorage on that device/browser.
- Memory photos are limited to about 1.2 MB each to reduce browser storage issues.
- The music player plays an audio file selected from your device; it does not stream a Spotify catalog.
- The Secret Room passphrase is a light privacy feature only. It is visible in the website's JavaScript source, so do not store sensitive information there. For real access control, use a server-side login/database.
- For GitHub Pages: upload `index.html` to the root of a GitHub repository, then enable Pages in repository Settings.
