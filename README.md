# Tacloban Beautified — Client Records

Responsive client directory using the clinic's existing Supabase Auth and `public.clients` table.

## Features
- Staff sign-in; no public sign-up
- Shared client directory across authorized devices
- Add, edit, view, and search client profiles
- Registration counts and mobile-friendly layout
- Uses existing Supabase Row Level Security (RLS)

## GitHub Pages
1. In repository **Settings → Pages**, choose **Deploy from a branch**.
2. Select `main` and `/ (root)`, then Save.
3. Wait for GitHub Pages to publish the site.
4. In Supabase Authentication → URL Configuration, add the published Pages URL to the allowed redirect URLs and set the Site URL as appropriate.

## Staff access
Create staff users in Supabase Authentication → Users and ensure each has a matching `public.profiles` row with an approved role. RLS determines which records they can access.

## Privacy and security
Client information is sensitive. Keep this repository private if possible, restrict repository and Supabase access to authorized personnel, use strong unique passwords, and test staff permissions before entering real client information. The browser key in `config.js` is a publishable key; never put a service-role or secret key in frontend files. Follow applicable Philippine Data Privacy Act requirements.
