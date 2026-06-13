# Peter Jonhera — Portfolio PWA (Flask)

## Project structure
```
simple_flask_app/
├── app.py
├── requirements.txt
├── static/
│   ├── js/
│   │   └── serviceworker.js
│   ├── images/
│   │   └── generate-icons.html
│   └── manifest.json
└── templates/
    └── index.html   ← all CSS & JS are inline in this file
```

## Setup & run locally
```bash
python -m venv venv
source venv/bin/activate   # Windows: venv\Scripts\activate
pip install -r requirements.txt
python app.py
```
Then open http://127.0.0.1:5000

## Why everything is inline now
`templates/index.html` contains its own `<style>` and `<script>` blocks, so there
are no separate CSS/JS files to misplace or 404 on. This avoids the "unstyled
page" problem caused by static asset paths not resolving correctly after
extracting the zip.

## Generate icons
1. Open `static/images/generate-icons.html` directly in a browser.
2. Right-click each canvas → "Save Image As" → save as `icon-32.png`, `icon-192.png`, `icon-512.png` into `static/images/`.

## How the PWA pieces fit together
- `/manifest.json` is served by a dedicated Flask route (file lives at `static/manifest.json`) with the correct `application/manifest+json` mimetype.
- `/serviceworker.js` is served from the site root (file lives in `static/js/serviceworker.js`) with a `Service-Worker-Allowed: /` header so it can control the entire site.
- The service worker caches the app shell (`/`, manifest, icons) for offline use.

## Deploying
- Any WSGI host (Gunicorn + Nginx, PythonAnywhere, Render, cPanel Passenger, etc.) will work.
- Make sure HTTPS is enabled — Service Workers require a secure context.
- After updating cached files, bump `CACHE='pj-v1'` → `'pj-v2'` in `serviceworker.js` so clients fetch fresh files.

Built by Peter Jonhera · oilchange.co.zw · Norton, Zimbabwe
