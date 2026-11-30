# Bible Explorer Website

A daily Bible devotional site **for kids** (parents and other grown-ups
are the ones who usually visit and download). Plain static HTML/CSS/JS
with a [Supabase](https://supabase.com) backend. No build step, no
framework, no server-side code of our own.

The site does three things, kept deliberately simple:

- **Download devotionals**: pick a volume on the signup page and get an
  instant free e-copy (PDF) download link right on the page; the
  request is also logged to the `subscribers` list.
- **Order on Amazon**: every volume links to its print edition on
  Amazon.ca (checkout is handled by Amazon). Signed-in readers can
  also download the free e-copy from the Buy page and share a volume
  with a friend.
- **Forum**: a simple community chat where anyone can read short
  reflections on the day's lesson, and posting requires signing in
  with a magic link (no password).

Plus an **admin page**: add/edit/remove volumes (cover thumbnail +
e-copy PDF upload, straight to Supabase Storage), moderate forum
posts, and follow up on shared-volume requests, all gated to
allowlisted admin emails.

**Repo:** https://github.com/Bex-Labs/bible_explorer
**Supabase project:** https://fmorjnjlwkgfunhcxsll.supabase.co
(Project ref `fmorjnjlwkgfunhcxsll`; the publishable key in
`js/config.js` is already set and is safe to expose — Row Level
Security in `supabase/schema.sql` is what actually controls access.
Never put a service-role key in client-side code.)

## Design

White background, black text, one restrained green accent (a cheerful
yellow highlight used sparingly), square edges throughout, generous
spacing. Friendly for kids, calm for parents. The design tokens live
at the top of `css/styles.css`.

## Project structure

```
bible-explorer/
├── index.html          Home page
├── about.html          About the devotional
├── signup.html         Request a volume, get an instant download link
├── buy.html            Volumes: download e-copies / order print on Amazon
├── forum.html          Community forum (Supabase Auth + posts)
├── admin.html          Admin: manage volumes + moderate posts
├── reading-plan.html   Reading plan & sample lessons
├── 404.html            Not-found page
├── css/
│   └── styles.css      Shared design system (colors, type, components)
├── js/
│   ├── config.js           Supabase URL/key + fallback volume list (with Amazon URLs)
│   ├── supabase-client.js  Initializes the Supabase client
│   ├── volumes.js          Loads the volume catalog for buy/signup
│   ├── nav.js              Mobile nav toggle + active link highlighting
│   ├── signup.js           Signup form → `subscribers` table
│   ├── buy.js              Sign-in gate for downloads + share-a-friend
│   ├── forum.js            Auth + posts → `posts` table
│   └── admin.js            Admin auth + volumes/moderation/shares panels
├── assets/
│   ├── Biblexplorer_logo.gif   Site logo, used in the header + footer
│   ├── logo.svg                Original placeholder logo, unused now
│   └── favicon.svg
└── supabase/
    └── schema.sql          Run this in Supabase to create tables, policies,
                            Storage buckets, and Data API grants
```

## 1. Supabase setup

`js/config.js` already points at the live project. In the Supabase
Dashboard:

1. **SQL Editor** → paste in `supabase/schema.sql` and run it (safe to
   re-run). It creates:
   - `subscribers`: name, email, country, age group, and which volume
     was requested. Public **insert** only; nobody can read the list
     from the client, keeping emails private.
   - `admins`: allowlist of admin emails (seeded with
     `bexinnovation@outlook.com`). Only ever read by the
     security-definer `is_admin()` function.
   - `volumes`: the catalog shown on the Buy page (day range, Amazon
     link, thumbnail, download link). Public **read**, admin-only
     write. Seeded with the 7 current volumes and their Amazon.ca
     links.
   - `posts`: forum reflections with a `status` (`visible`/`hidden`).
     Anyone can read visible posts; only signed-in users can post, as
     themselves; admins can hide/delete anything.
   - `volume_shares`: "share this volume with a friend" requests.
     Signed-in readers create them; only admins can read/update them.
   - Storage buckets `volume-thumbnails` (public read, admin-only
     write, images only, 5 MB max) and `volume-downloads` (public
     read, admin-only write, PDFs only, 50 MB max), with their
     `storage.objects` policies.
   - Explicit Data API **grants** for the tables above (Supabase no
     longer auto-grants these to new tables; RLS still governs what
     each grant actually allows).
2. **Authentication → Providers**: make sure **Email** is enabled
   (magic link / OTP is on by default).
3. **Authentication → URL Configuration**: add the deployed site URL
   (e.g. `https://biblexplorer.ca`, plus `http://localhost:8080` while
   testing) to the allowed redirect URLs, so magic-link sign-in works
   on the forum, Buy, and admin pages.

To add another admin: `insert into public.admins (email) values
('someone@example.com');` in the SQL Editor.

## 2. Managing volumes

Go to `admin.html`, sign in with an admin email (magic link), then:

- **Add a volume**: volume number, day range, Amazon link, and
  optionally a cover thumbnail and the e-copy PDF, then **Add Volume**.
- **Edit a volume**: change any field in its card (or attach a new
  thumbnail/PDF to replace the current one) and click **Save**.
- **Delete a volume**: removes it from the Buy page immediately.

Both file types upload **directly from the browser to Supabase
Storage** (`volume-thumbnails` / `volume-downloads`); the resulting
public URL is saved on the volume row. There is no upload server.

The Buy page always reflects the `volumes` table live. `js/config.js`
keeps a small fallback list (with the same Amazon URLs) that is only
used if Supabase can't be reached at all.

Current Amazon.ca listings (also in `js/config.js` and seeded in
`schema.sql`):

| Volume | Days | Amazon.ca |
|---|---|---|
| 1 | 1–90 | https://www.amazon.ca/dp/B0F84KSSTN |
| 2 | 91–180 | https://www.amazon.ca/dp/B0F4RGPRQ5 |
| 3 | 181–270 | https://www.amazon.ca/dp/B0F89DN85G |
| 4 | 271–360 | https://www.amazon.ca/dp/B0FVVM42PN |
| 5 | 361–450 | https://www.amazon.ca/dp/B0GHXYLLNY |
| 6 | 451–540 | https://www.amazon.ca/dp/B0GXW6VL8P |
| 7 | 541–630 | https://www.amazon.ca/dp/B0H99L8DBW |

## 3. How the free e-copy request works

`signup.html` shows a dropdown of every volume in the `volumes` table
alongside name/email/country fields. On submit, the request is saved
to `subscribers`, and if that volume has a `download_url` set, a
**Download Volume N Now** button appears immediately on the page. No
email is sent. If the volume has no download link yet, the visitor
sees a "we've saved your request" message instead.

## 4. Downloading from the Buy page, and sharing

Buying on Amazon is public, no sign-in needed. Downloading a free
e-copy requires magic-link sign-in (same flow as the forum and admin).
Once signed in, each volume with a download link shows a **Download
E-Copy** button and a **Share This Volume** button; sharing saves a
row to `volume_shares` for an admin to follow up by hand from
`admin.html`'s **Shared Requests** tab (nothing is emailed
automatically).

## 5. Moderating the forum

`admin.html`'s **Community Moderation** tab lists every post with
**Hide**/**Unhide** and **Delete**. Posts go live immediately;
hiding removes a post from the public feed without deleting it.

## 6. Preview locally

Any static file server works:

```bash
python3 -m http.server 8080
# or: npx serve .
```

Then open `http://localhost:8080`. (Opening the HTML files via
`file://` mostly works, but a local server is more reliable for the
forum/signup flows.)

## 7. Deploy: Cloudflare Pages + Supabase

The site is fully static, so deploy it to Cloudflare Pages:

1. Push this repo to GitHub.
2. In Cloudflare → **Workers & Pages → Create → Pages → Connect to
   Git**, pick `Bex-Labs/bible_explorer`.
   - **Build command:** none (leave blank)
   - **Build output directory:** `/` (repo root)
3. Attach the custom domain `biblexplorer.ca` under the Pages
   project's **Custom domains** tab (DNS already runs through
   Cloudflare).
4. Add `https://biblexplorer.ca` (and any Pages preview domain you
   use) to Supabase **Authentication → URL Configuration → Redirect
   URLs**, or magic-link sign-in will fail.

Every push to the connected branch deploys automatically. Supabase
remains the only backend: Auth, database, and file storage.

(GitHub Pages, Netlify, or Vercel would also work — same settings:
no build command, publish the repo root — but Cloudflare Pages is
the chosen host.)

## Next steps / ideas

- **Actually send an email too**: a Supabase Database Webhook (on
  `subscribers` or `volume_shares` insert) → a Supabase Edge Function
  → an email provider (Resend, Postmark, SendGrid) could email the
  PDF or a signup link automatically.
- **More Amazon marketplaces**: links are currently Amazon.ca only.
  Dedicated .com/.co.uk listings would need a second URL column and
  a region choice on the Buy page.
- **Approval-first moderation**: to review posts before they go
  public, change the `posts.status` default to `'pending'`, allow
  that value in the check constraint, and add an **Approve** action
  in `admin.html`.

## Migration note (November 2026)

This site previously deployed through cPanel and used a small PHP
endpoint (`api/upload.php`) on that hosting to receive e-copy PDF
uploads into a site-local `uploads/` folder. That has been removed:
uploads now go directly to Supabase Storage, deployment is a static
host (Cloudflare Pages), and there is no PHP, cPanel deploy file, or
`public_html` step anywhere in this repo anymore. Existing download
URLs that pointed at the old hosting's `uploads/` folder need to be
re-uploaded through `admin.html` so they get Supabase Storage URLs.
