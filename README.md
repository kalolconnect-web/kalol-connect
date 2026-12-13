# Kalol Connect — Gujarati + English

This is the deployable project bundle for the bilingual public website and its Supabase-backed admin control center.

## Files
- `index.html` — public Gujarati/English website; retains the existing Google Form CTA.
- `signin.html` — email/password sign-in and normal user signup. Signup never grants admin privileges.
- `admin.html` — admin-only CRUD for businesses, events, offers, homepage banner ads, categories, pricing plans and homepage settings. Supports edit, delete, publish/pause, and image uploads to Supabase Storage.
- `supabase-config.js` — browser-safe project URL and publishable key. Never put a service-role/secret key in this file.
- `supabase/schema.sql` — database tables, RLS policies and Storage bucket policies.
- `js/public-content.js` — loads published businesses, events, offers, ads, categories, pricing plans and supported homepage settings onto the public site.
- `manifest.json`, `service-worker.js` — basic PWA setup.

## Deploy
1. Extract the ZIP and upload the **contents** of this folder to the ROOT of a new GitHub repository. `index.html`, `admin.html`, `signin.html` and `supabase-config.js` must be at the root.
2. In Supabase SQL Editor, run the complete `supabase/schema.sql` script. If you ran an earlier version of the schema, run this updated script again so the `pricing_plans` table and its policies are created.
3. In Supabase Authentication → Users, create your own admin user and confirm it if email confirmation is enabled.
4. Copy that Auth user's UUID. In SQL Editor run (replace the placeholder):

   `insert into public.admin_users (user_id) values ('PASTE-AUTH-USER-UUID-HERE') on conflict do nothing;`

5. Open `signin.html`, sign in with that email/password, then open `admin.html`. Only users explicitly added to `admin_users` are admins.
6. Enable GitHub Pages for `main` branch and `/ (root)`.
7. Test a draft record first. Publish only verified business details, events, offers and paid advertisements.

## Admin features
- Businesses: create, edit, delete, publish, pause.
- Events / announcements: create, edit, delete, publish, pause, dates, location and poster image.
- Offers: create, edit, delete, publish, pause and validity dates.
- Banner ads: advertiser, headline, description, image, destination URL, placement, start/end schedule and publication status.
- Categories: create, edit, delete and publication status.
- Pricing plans: name, price, billing period, duration, description, feature list, CTA and featured flag.
- Homepage settings: `hero_title`, `hero_description`, `hero_card_title`, `hero_card_description`, `announcement_text`, `join_title`, `join_description`, `footer_description`, `hero_image_url`, `theme_navy`, `theme_gold`.

## Image uploads
Admin image uploads use the public `site-media` bucket created by the SQL script. The bucket is publicly readable so images can appear on the public site; uploads/updates/deletes are restricted to admins by Storage policies.

## Important
- This is a connected starter, not a substitute for testing. You must run the SQL script and explicitly authorize your admin user before login to `admin.html` will work.
- The public page displays published database records. Existing static bilingual text remains as fallback when no dynamic records exist.
- The existing Google Form remains the listing submission workflow. New submissions still require manual review before an admin creates/publishes a business listing.
- Never share your password or Supabase service-role key. The publishable key in `supabase-config.js` is designed for browser use; database security relies on RLS.
