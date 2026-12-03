# OJ SAMUEL MG — GitHub Pages website

## Files
All HTML pages, `style.css`, `app.js`, `config.js`, and `oj-samuel-mg-logo.png` belong in the repository root (same level).

## Publish
GitHub repository → Settings → Pages → Deploy from a branch → `main` → `/ (root)` → Save.

The site uses root-relative-to-project paths (`./style.css`, `./app.js`, `./config.js`, `./oj-samuel-mg-logo.png`) so it works when the repository is published as a GitHub Pages project site.

## Supabase
Edit `config.js` and add your Supabase project URL and public anon/publishable key. Never put a service-role key in browser code. Configure Row Level Security policies before enabling user data.

## Important
Tournament entries, payments, prize payouts, sponsor campaign controls and admin privileges are not production-enabled by this static frontend alone. They require trusted server-side functions, database policies, provider integrations and operational/legal review.
