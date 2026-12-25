# GEM/1 Desktop — PWA package

This folder is ready to publish at:

https://easylandx.github.io/gem/

## Files
- `index.html` — the GEM/1 app, with PWA and social-preview metadata added.
- `manifest.webmanifest` — install name, icon declarations, `/gem/` scope and standalone display.
- `sw.js` — service worker for app-shell caching and offline launch after the first successful visit.
- `icons/` — install icons, Apple touch icon and favicon.
- `og-preview.png` — 1200×630 Open Graph / social sharing preview.

## Deploy
1. Extract this ZIP.
2. Upload the contents of this folder into the repository's `gem/` directory (not the enclosing `gem-pwa` folder).
3. Commit and push to GitHub Pages.
4. Open `https://easylandx.github.io/gem/` over HTTPS.
5. Visit once while online, then test airplane/offline mode and the browser's Install app option.

## Notes
- PWA installation and service workers require HTTPS (GitHub Pages provides HTTPS).
- The service worker caches the app shell on first visit. A first online visit is required before offline launch.
- Social platforms may cache Open Graph previews. If an old preview persists after deployment, use the platform's URL debugger or share a versioned URL such as `?v=2`.
