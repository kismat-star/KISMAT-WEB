# Deploy Guide — Kismat Patel Portfolio

A single-file static site. No build step, no framework, no dependencies.
`index.html` contains everything (fonts, photo, styles, scripts).

## 1. Upload to GitHub

1. On github.com, click **New repository** → name it (e.g. `portfolio`) → **Create**.
   Keep it Public (needed for the free Vercel flow below).
2. Click **uploading an existing file**, then drag **all five files from this folder**
   (`index.html`, `og-cover.jpg`, `robots.txt`, `README.md`, `DEPLOY.md`) into the
   upload area — drag the files themselves, not the folder.
   Important: `index.html` must sit at the **root** of the repo, not inside a subfolder.
3. Click **Commit changes**.

## 2. Deploy on Vercel

1. Go to vercel.com and sign in with your GitHub account.
2. Click **Add New → Project**.
3. Find the repo you just created and click **Import**.
4. Vercel auto-detects it as a static site:
   - Framework Preset: **Other**
   - Build Command: *(leave empty)*
   - Output Directory: *(leave empty)*
5. Click **Deploy**. After ~30 seconds your site is live at
   `https://<repo-name>.vercel.app`.

## Updating the site later

1. Replace `index.html` with a new version (GitHub → open the file → edit → commit,
   or upload again).
2. Vercel redeploys automatically on every commit — nothing else to do.

## 3. Get found on Google (your name searches)

The site is already optimized for name searches — structured data (schema.org
ProfilePage + Person), Open Graph, geo tags for Ahmedabad, and the name variants
people may type ("Kismat Patel", "Kismat Pate", "Patel Kismat") are all baked in.
To get indexed fast:

1. **Google Search Console** (search.google.com/search-console) → sign in with your
   Google account → add your live `vercel.app` URL as a "URL prefix" property →
   verify → use **URL Inspection** → "Request Indexing".
2. **Bing Webmaster Tools** (bing.com/webmasters) → import the site from Google
   Search Console → submit.
3. **Link your profiles**: put the portfolio URL in your Instagram bio and LinkedIn
   "Website" field. Links pointing to the site are what push it above other people
   with the same name.
4. Be patient: first indexing takes a few days; name searches typically settle
   within 1–4 weeks.

## Notes

- Do not rename `index.html` — it is the page Vercel and GitHub Pages serve at `/`.
- Keep `og-cover.jpg` next to `index.html` — it is the preview image shown when the
  site is shared on WhatsApp / LinkedIn / Instagram DMs.
- The file is ~320 KB because fonts and photography are embedded inside it.
- Custom domain (optional): Vercel → your project → Settings → Domains → Add.
  After connecting one, send the domain so the canonical and og:url tags can be set
  to it — the last 5% of SEO.
