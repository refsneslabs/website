# refsneslabs.com

Static company website for Refsnes Labs, served by GitHub Pages from the `main` branch.

- `index.html`, `privacy.html`, `404.html`, `style.css`, `favicon.svg`: the site.
- `CNAME`: custom domain for GitHub Pages.
- `.nojekyll`: serve files as-is, so `/.well-known/` is published.
- `.well-known/apple-app-site-association`: iOS Universal Links for `/p/<id>` QR labels. Add the app ID (`TEAMID.bundle.id`) to `appIDs` once the Apple Developer account exists.
- `404.html`: also the fallback for `/p/<id>` when the app is not installed (GitHub Pages has no rewrites), detected with a small script.
- Later: `.well-known/assetlinks.json` for Android App Links.
