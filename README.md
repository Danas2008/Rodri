# Rodrigo Nardiz Aguilera: Football CV

A single-page static CV website. Plain HTML, CSS and JS: no build step.

```
index.html     page content
style.css      styles, including the print (PDF) layout
script.js      count-up stats, scroll animations, nav, print button
favicon.svg    site icon
assets/        photos (see assets/README.md)
```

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

### Social preview (link sharing)

When the link is shared on WhatsApp, iMessage, Facebook, LinkedIn or X, it shows
`assets/og-image.jpg` (1200 × 630) with the title and description from the Open Graph and
Twitter tags in `index.html`.

These tags need the full live address. They are set to `https://rodri.pages.dev/`, which is
what you get if the Cloudflare Pages project is named `rodri`. If your address is different,
replace `https://rodri.pages.dev` in the 4 places marked in the `<head>` of `index.html`.

To check the preview after deploying, paste the link into https://www.opengraph.xyz.
Apps cache previews, so a link shared before a change may keep showing the old one for a while.

## Download PDF

The **Download PDF** button opens the browser's print dialog. Choose **Save as PDF**. A print stylesheet
turns the page into a clean, one-page A4 CV. For best results, turn off "Headers and footers" in the
print dialog.
