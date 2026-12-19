# refsneslabs.com

Static company website for Refsnes Labs, served by GitHub Pages from the `main` branch.

- `index.html`, `privacy.html`, `404.html`, `style.css`, `favicon.svg`: the site.
- `CNAME`: custom domain for GitHub Pages.
- `.nojekyll`: serve files as-is, so `/.well-known/` is published.
- `.well-known/apple-app-site-association`: iOS Universal Links for `/p/<id>` QR labels. App ID `CYR7P89P55.com.refsneslabs.storage` (Apple Team ID + iOS bundle identifier). If the bundle identifier changes, change it here too.
- `404.html`: also the fallback for `/p/<id>` when the app is not installed (GitHub Pages has no rewrites), detected with a small script.
- Later: `.well-known/assetlinks.json` for Android App Links.
