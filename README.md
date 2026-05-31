# InstaFrame Studio — PWA

An installable, offline-capable web app for framing images to Instagram formats
without losing any content. Images only. No AI, no quality loss — only crop / scale /
fit / background canvas.

## What's in this folder

```
index.html               The full app
manifest.webmanifest     Install metadata (name, icons, colors)
sw.js                    Service worker — makes the app work offline
icons/                   App icons (normal + maskable, 180/192/512)
README.md                This file
```

## Why it must be hosted (not opened as a file)

A real PWA requires a **service worker**, and browsers only allow service workers
over **https** (or `http://localhost`). Opening `index.html` directly from your
disk (`file://`) will run the app, but it will NOT install or work offline.
So upload this folder to any static host. All of these are free and take minutes:

### Option A — Netlify Drop (easiest, no account setup)
1. Go to https://app.netlify.com/drop
2. Drag this whole `pwa` folder onto the page.
3. You get a live https URL instantly. Open it on your phone.

### Option B — GitHub Pages
1. Create a repo, upload the contents of this folder to it.
2. Settings → Pages → deploy from `main` branch, root.
3. Use the provided `https://<you>.github.io/<repo>/` URL.

### Option C — Cloudflare Pages / Vercel
Create a project, upload the folder as static files. No build step needed.

## Installing on your phone

**iPhone (Safari):** open the URL → Share → **Add to Home Screen**.
**Android (Chrome):** open the URL → you'll get an **Install app** prompt
(or menu ⋮ → Install app / Add to Home screen).

After install it launches fullscreen with its own icon, and works **offline** —
losing the original file no longer matters, because it lives on the home screen.

## Updating the app later

If you edit `index.html`, bump the cache version in `sw.js`
(change `instaframe-v1` to `instaframe-v2`, etc.) and re-upload. Phones will pull
the new version on next launch.

## Local testing (optional, for developers)
```
cd pwa
python3 -m http.server 8000
# open http://localhost:8000  (service worker works on localhost)
```
