# OJ SAMUEL MG — HTML / CSS / JavaScript + GitHub + Supabase

A static multi-page website starter for a global mobile esports platform.

## Included pages
Home, games, tournaments, live arena, rankings, sponsors, news, player dashboard, login, teams, admin overview and sponsor campaign manager.

## 1. Run locally
You can open `index.html` directly for the demo, but using a local server is better:
```bash
python -m http.server 8000
```
Open `http://localhost:8000`.

## 2. Create Supabase project
1. Create a project at https://supabase.com.
2. Open SQL Editor and run `supabase/schema.sql`.
3. Open Project Settings → API.
4. Copy the Project URL and anon/publishable key.
5. Paste them into `assets/js/config.js`.
6. Never paste the `service_role` key into browser code.

The login page supports Supabase email/password sign-up and sign-in once configured. Configure email confirmation and allowed redirect URLs in Supabase Auth settings.

## 3. Upload to GitHub
1. Create a new repository, e.g. `oj-samuel-mg-esports-platform`.
2. Upload the extracted project files or use Git:
```bash
git init
git add .
git commit -m "Initial OJ SAMUEL MG website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/oj-samuel-mg-esports-platform.git
git push -u origin main
```

## 4. Hosting
Connect the GitHub repository to a static host such as Netlify or Cloudflare Pages. Set the publish directory to the repository root. Add your custom domain after testing.

## Security and production gaps
This is a frontend foundation, not a fully operational tournament system. Admin pages are previews only. Before production:
- Implement server-side admin authorization and role management.
- Add secure API/Edge Functions for tournament approvals, referee decisions, sponsor changes and payouts.
- Tighten RLS after testing with real user roles.
- Add payment provider integration with server-side webhook verification and idempotency.
- Add audit logs, monitoring, backups, rate limits and MFA.
- Complete legal and publisher rights review for every target country/game.
- Paid competitions remain disabled until legal and operational approval.

## Brand assets
The supplied OJ SAMUEL MG gaming logo is stored at `assets/images/oj-samuel-mg-logo.png` and is used in the site header, footer and browser icon.
