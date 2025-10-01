# KickDrillz Landing (Netlify-ready) — 20251001-193740

## Files
- `index.html` — main site; all nav/card links go to `request-info.html`.
- `request-info.html` — Netlify Forms (file upload enabled).
- `thanks.html` — confirmation page.
- `assets/` — images (logo, apparel).
- `_redirects` — lets `/thanks` resolve to `thanks.html`.

## Deploy (GitHub → Netlify)
1. Upload these files to a new GitHub repo (root).
2. Netlify → Add new site from Git → choose repo. No build command. Publish dir: `/`.
3. Submit the form once from `/request-info.html` to register it in Netlify **Forms**.

## Domain
CNAME `www` → your `*.netlify.app`, and redirect root `@` → `https://www.kickdrillz.com`.
