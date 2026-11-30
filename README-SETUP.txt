CREST BRIDGE NEWS TV — WEBSITE PACKAGE

FILES TO UPLOAD TO THE ROOT OF YOUR EXISTING GITHUB REPOSITORY
1. index.html
2. admin.html
3. supabase-config.js

Keep these three files together in the repository's main/root folder.
Do not rename supabase-config.js. The two HTML pages load it by that exact name.

WHAT IS INCLUDED
- Responsive public homepage with top story, breaking-news ticker, latest news,
  category filters, in-page full article reader, video reports, sponsor board,
  and announcement board.
- Admin dashboard with login, role check, news CRUD, categories, sponsor adverts,
  announcements, and image uploads to the crest-bridge-media Storage bucket.
- Supabase configuration using the project's public publishable key.

IMPORTANT SETUP NOTES
- The existing Supabase database tables must exist with the columns previously
  created for this project.
- The admin login account must have app_metadata.role = "admin".
- Storage bucket name must be crest-bridge-media, public read enabled, and admin
  upload policies must permit the admin role.
- Public SELECT policies are required for anon visitors on:
  news_articles, news_categories, sponsor_ads, announcements.
- The news_articles table must include video_url.
- News uses status='published'; sponsor_ads and announcements use status='active'.
- The admin dashboard uses authenticated INSERT/UPDATE/DELETE policies.
- Never put a Supabase service_role or secret key in this package or any browser file.
- If Supabase reports an RLS/permission error, stop and share the exact error text;
  do not disable RLS or make tables publicly writable.

After uploading, open the homepage and admin page and test one feature at a time.
GitHub Pages may take a few minutes to publish after a commit.
