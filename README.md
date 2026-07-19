# CoCoPIE GitHub Pages Website

A lightweight, responsive company website for CoCoPIE. It is built with plain HTML, CSS, and JavaScript and requires no build process or external dependencies.

## Files

- `index.html` — page content and structure
- `styles.css` — responsive design and visual styling
- `script.js` — mobile menu, scroll effects, section highlighting, and reveal animation
- `assets/favicon.svg` — browser icon
- `.nojekyll` — tells GitHub Pages to serve the files without Jekyll processing
- `CNAME` — connects the site to `www.cocopie.ai`

## Preview locally

From this directory, run:

```bash
python3 -m http.server 8000
```

Then open `http://localhost:8000`.

## Publish with GitHub Pages

1. Create a GitHub repository, for example `cocopie-website`.
2. Copy all files in this folder into the repository root.
3. Commit and push the files to the `main` branch.
4. In GitHub, open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the `main` branch and `/ (root)`, then click **Save**.
7. GitHub will publish the site at a `github.io` address.

## Use the existing `www.cocopie.ai` domain

This package includes a `CNAME` file containing:

```text
www.cocopie.ai
```

In the DNS provider for `cocopie.ai`:

- Set the `www` CNAME record to `<YOUR-GITHUB-USERNAME>.github.io`.
- In **GitHub → Settings → Pages**, enter `www.cocopie.ai` as the custom domain.
- Enable **Enforce HTTPS** after GitHub verifies the DNS setup.

To test only on the default `github.io` address, temporarily delete the `CNAME` file before publishing.

## Customize

The site intentionally uses no external photos, videos, or font services. The logo mark is an editable inline SVG. Company text, links, address, and email are in `index.html` and can be changed directly.
