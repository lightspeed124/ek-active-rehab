# EK Active Rehab Website

One-page website for **EK Active Rehab** — active rehabilitation, kinesiology, and mobile service (we come to you).

## Contents

- Sticky header with logo and nav (Home, Services, Our Practice, Contact)
- Hero with tagline and main heading
- Services: Physiotherapy, Rehabilitation Therapy, Dry Needling (image + text cards)
- Opening hours
- Contact: phone, email, address, Facebook
- Footer

## Run locally

From this folder:

```bash
python3 -m http.server 8000
```

Then open **http://localhost:8000**

## Deploy

See **[DEPLOY.md](DEPLOY.md)** for step-by-step Netlify, Vercel, or GitHub Pages deployment.

## Files

- `index.html` – page structure and content
- `style.css` – layout and responsive styles
- `script.js` – mobile menu toggle
- `images/` – logo and service photos (replace with your own as needed)

## Customise

- Update contact details in `index.html` (phone, email, address, Facebook URL).
- Replace images in `images/` with your own (same filenames or update the `src` in the HTML).
