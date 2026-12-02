# Erick. portfolio site

A single static page: `index.html`, plus `assets/` for images.

## Before you publish
Open `index.html` and search for these placeholders:
- `YOUR_EMAIL` and `[your email]`
- `YOUR_PHONE` and `[your phone]`
- `YOUR_HANDLE` and `[@your handle]`

## Publish on GitHub Pages
1. Create a new repo (for example `portfolio`) and upload everything in this folder, including the hidden `.nojekyll` file.
2. Go to the repo's **Settings → Pages**. Under "Build and deployment," choose **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. After a minute, the site is live at `https://<your-username>.github.io/portfolio/`.

## Custom domain (for example imwitherick.com)
1. Buy the domain (Porkbun, Namecheap, or Cloudflare).
2. In **Settings → Pages → Custom domain**, enter the domain and save. GitHub adds a `CNAME` file for you.
3. At your domain registrar, add the DNS records GitHub shows you: four `A` records for the root domain, plus a `CNAME` for `www` pointing to `<your-username>.github.io`.
4. Once DNS connects, tick **Enforce HTTPS**.
