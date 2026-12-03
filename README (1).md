# Packing Station Live

Digital packing station checklist for the Feed mill (form AI-IMS-AFM-F-02) and the Flour mill (form AI-IMS-OFM-F-08a).

- **App:** `index.html`, a single self-contained page hosted on GitHub Pages.
- **Data, logins and security rules:** Supabase project `packing-station` (Mumbai region).
- `.nojekyll` tells GitHub Pages to serve the page as-is.

## Publish on GitHub Pages

1. On github.com, click **New repository**. Name it `packing-station`, choose **Public**, and click **Create repository**.
2. Click **uploading an existing file**, drag in `index.html`, `README.md` and `.nojekyll`, then click **Commit changes**.
3. Go to **Settings → Pages**. Under **Build and deployment**, set Source to **Deploy from a branch**, choose branch `main` and folder `/ (root)`, then click **Save**.
4. After about a minute, the site is live at `https://YOUR-GITHUB-USERNAME.github.io/packing-station/`. Tick **Enforce HTTPS** on the same page if it's offered.

Free GitHub Pages needs a **public** repository. That's safe here: the page contains only Supabase's publishable key, which is designed to be public, and the database rules protect all data. No passwords or secret keys are in any file.

## Update the app

Open `index.html` in the repository, click the pencil icon or upload a new version, then click **Commit changes**. The live site updates within a minute or two.

## Keep Supabase awake

On the Supabase Free plan, a project is paused after about a week with no use. Daily use on the packing lines keeps it awake. If it's ever paused, open the Supabase dashboard and click **Restore project**. For an official QC record, the Pro plan avoids pausing and adds daily backups.
