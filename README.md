# Forex Official University — landing page

Static landing page (no build step): `index.html` + `styles.css` + `assets/`.

## Deploy to Vercel

```bash
npm i -g vercel   # once
cd ~/Desktop/dur-webpage
vercel            # preview deploy
vercel --prod     # production deploy
```

Or drag the folder onto https://vercel.com/new. The `.vercelignore` file keeps the
design PDF and source photos out of the deployment.

## Before going live

- Download buttons link to `forex-official-university.apk` (served from the site root).
  Replacing the APK = overwrite that file and redeploy.
- `index.html` → the social row in the closing section uses placeholder accounts, marked
  with a `TODO` comment. Replace the Instagram handle, WhatsApp number (both in the
  `wa.me/...` link and the visible text), Facebook page and email address.
- `index.html` → the About Us paragraph is marked with a `TODO` comment. Swap in the
  official statement when it is ready.
