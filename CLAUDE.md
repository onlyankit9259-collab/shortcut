# Shortcut Guru — agent notes

Static website (plain HTML/CSS/JS, no build step) listing keyboard shortcuts.

- Pages: `index.html` plus one page per topic (`windows-shortcuts.html`, `ms-word-shortcuts.html`, etc.).
- PWA: `manifest.json`, `service-worker.js`, `icons/`. Bump the cache version in `service-worker.js` when changing cached files.
- When adding a new page, also add it to `sitemap.xml` and link it from `index.html`.
- `android/` holds the Android wrapper app; `pdf/` holds downloadable PDFs.
- Keep pages mobile-friendly and lightweight; do not add frameworks.
