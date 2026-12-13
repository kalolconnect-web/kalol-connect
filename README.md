# Kalol Connect — connected website + admin

The public website (`index.html`) and admin dashboard (`admin.html`) share one Supabase database. When an authorized admin adds or publishes a business, it appears on the public website after refresh.

## 1. Create the database
1. Create a project at https://supabase.com/
2. Open **SQL Editor** in the project.
3. Copy all of `supabase-schema.sql` into the editor and run it.

## 2. Create your admin login
1. Open **Authentication → Users** in Supabase and create an admin user with your email and a strong password.
2. Copy the user's UUID.
3. In SQL Editor, run this, replacing the example UUID:
   `insert into public.admin_users (user_id) values ('PASTE-ADMIN-USER-UUID-HERE');`
Only allow-list accounts you trust.

## 3. Configure the website
1. In Supabase project settings, find the **Project URL** and **anon/public key**.
2. Open `supabase-config.js` and replace the two `YOUR_...` values.
3. Never use a `service_role` or secret key in browser files.

## 4. Test the connection
Upload all five files to the root of a GitHub repository:
- `index.html`
- `admin.html`
- `supabase-config.js`
- `supabase-schema.sql`
- `README.md`

Then enable GitHub Pages: **Settings → Pages → Deploy from a branch → main → /(root)**.

Open the Pages website, then open `admin.html`, sign in, and add a test listing with status **Published**. Refresh the homepage; the listing should appear.

## What this first connected version includes
- Public business directory and search.
- Admin sign-in.
- Add, edit, publish, pause and delete business listings.
- Shared live database between public site and admin.

Promotions, image uploading, category management, PWA installation and advanced analytics are later phases. This starter uses direct photo URLs for now. Do not collect customer personal data until you have reviewed privacy, consent and retention requirements.
