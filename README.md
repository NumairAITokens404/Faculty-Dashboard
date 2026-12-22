# JASHN Faculty Postcards

Create personalized faculty postcards for JASHN, CSB Freshers ’26. Enter a name, choose a portrait, preview the design, and download a JPG directly from your browser.

## Features

- Live name and portrait preview.
- Uncropped portrait placement in the export.
- Automatic name sizing for longer names.
- 1200 × 1800 pixel JPEG export, suitable for a 4 × 6 inch print at 300 pixels per inch.
- Download filenames generated from the faculty name.

## Run locally

Use Node.js 22 LTS and npm:

```bash
git clone https://github.com/NumairAITokens404/Faculty-Dashboard.git
cd Faculty-Dashboard
npm install
npm run dev
```

Open the URL printed by Vite. Enter both a name and a photo to enable download.

## Build and deploy

```bash
npm run build
npm run preview
```

Publish `dist/` on a static host. For Vercel, use `npm run build` and output directory `dist`. No database or API keys are required.

## How it works

Vanilla JavaScript updates the preview, then uses the Canvas API to compose the background, portrait, event typography, and name into a JPEG. Photos stay in the browser; the app has no photo-upload endpoint.

| File | Purpose |
| --- | --- |
| `index.html` | Form and postcard preview |
| `app.js` | Image handling, canvas drawing, and export |
| `style.css` | Layout and visual design |
| `disco-background.png` | Postcard background |

The browser waits for fonts before exporting. Keep the background and referenced font resources available when hosting.
