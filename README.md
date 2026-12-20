# Kishan Kumar — Portfolio

Zero-dependency static portfolio site showcasing five real shipped products:

- **Papertrail** — `https://papertrail-three.vercel.app` (443 browser-local work tools)
- **KagazFlow** — `https://kagazflow.vercel.app` (AI WhatsApp document checks for India)
- **Trainify** — `https://trainify-umber.vercel.app` (Indian Railways scenic shot planner)
- **FeeZap** — `https://feezap.130-210-42-252.sslip.io/` (Monthly fee collection & UPI receipts)
- **RideIt** — `https://ride-it-mauve.vercel.app` (University-gated student network)

## Local preview

```bash
python3 -m http.server 4173
```

Open `http://localhost:4173`.

## Deploy to GitHub Pages

Push to the `main` branch. `.github/workflows/pages.yml` publishes the static site automatically via GitHub Pages.

## Add contact links

Edit the `PROFILE` object at the top of `app.js` to set your public email address (optional).
