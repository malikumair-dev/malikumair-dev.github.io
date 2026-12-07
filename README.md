# Malik Umair — Portfolio

A static, dependency-free portfolio site: plain HTML, CSS and JavaScript, with no build step.

## Structure

```
index.html        Main page (all content lives here)
404.html          Not-found page
css/styles.css    Theme, layout, light/dark palettes
js/main.js        Theme toggle, mobile nav, scroll reveal, copy-email
assets/           Favicon and résumé PDF
netlify.toml      Netlify config with security headers
robots.txt
```

## Before you deploy

1. **Add the résumé:** copy the PDF to `assets/Malik-Umair-Resume.pdf`. The download buttons link to that file.
2. **Profile links:** in the Contact section of `index.html`, replace the `#` placeholders for LinkedIn and GitHub, or delete those lines.
3. **Optional:** after you choose a domain, add `<link rel="canonical">` and `og:url` / `og:image` tags to `index.html`.

## Preview locally

```bash
npx serve .
# or
python -m http.server 8080
```

## Deploy

- **Netlify:** drag the folder onto app.netlify.com/drop, or connect the repository. No build command is needed; the publish directory is `.`.
- **Vercel:** run `npx vercel` in this folder and pick the "Other" framework preset.
- **GitHub Pages:** live at https://malikumair-dev.github.io, published from the `main` branch root. Push to `main` and it redeploys in 1–2 minutes.
- **Azure Static Web Apps / AWS S3 + CloudFront:** upload the folder as-is.

## Customising the theme

All colours are CSS variables at the top of `css/styles.css` (`:root` for light, `[data-theme="dark"]` for dark).
The palette uses ink navy (`#0f1b2d`), warm parchment (`#f6f3ec`), muted brass (`#a9773a`) and sage (`#5e7a6b`).
# malikumair-dev.github.io
# malikumair-dev.github.io
