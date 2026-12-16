# refsneslabs.com

Static company website for Refsnes Labs, served by GitHub Pages from the `main` branch.

- `index.html`, `privacy.html`, `404.html`, `style.css`, `favicon.svg`: the site.
- `CNAME`: custom domain for GitHub Pages.
- `.nojekyll`: serve files as-is, so `/.well-known/` is published.
- `.well-known/apple-app-site-association`: placeholder for iOS Universal Links (`/p/<id>` QR links). Fill in `appIDs` (TEAMID.bundle.id) once the Apple Developer account exists.
