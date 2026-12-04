# Rodrigo Nardiz Aguilera: Football CV

A single-page static CV website. Plain HTML, CSS and JS: no build step.

```
index.html     page content
style.css      styles, including the print (PDF) layout
script.js      count-up stats, scroll animations, nav, print button
favicon.svg    site icon
assets/        put the profile photo here as rodri.jpg
```

## Add the photo

Save a portrait photo as `assets/rodri.jpg` (see `assets/README.md`).

## Preview locally

Open `index.html` in a browser, or run a small server:

```
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy

### 1. Push to GitHub

```
git add .
git commit -m "Update CV"
git push
```

### 2. Host on Cloudflare Pages

1. Go to the Cloudflare dashboard → **Workers & Pages** → **Create** → **Pages** → **Connect to Git**.
2. Pick the `Rodri` repository.
3. Build settings:
   - Framework preset: **None**
   - Build command: *(leave empty)*
   - Build output directory: `/`
4. Click **Save and Deploy**. The site goes live at `https://<project>.pages.dev`.

Every push to `main` redeploys automatically. You can add a custom domain under the project's **Custom domains** tab.

### Social preview image

Link previews (WhatsApp, iMessage, LinkedIn) need an absolute image URL. After the first deploy, change the
`og:image` line in `index.html` to the full address, for example:

```html
<meta property="og:image" content="https://<project>.pages.dev/assets/rodri.jpg">
```

## Download PDF

The **Download PDF** button opens the browser's print dialog. Choose **Save as PDF**. A print stylesheet
turns the page into a clean, one-page A4 CV. For best results, turn off "Headers and footers" in the
print dialog.
