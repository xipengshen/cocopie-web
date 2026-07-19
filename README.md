# CoCoPIE GitHub Pages Website

A lightweight company website for CoCoPIE with a **complete local snapshot of the XGen v1.4.1 documentation** in the published GitHub Pages artifact. The site uses plain HTML, CSS, and JavaScript.

## What is included

- `index.html` — company website
- `styles.css`, `script.js`, and `assets/` — company-site styling and behavior
- `docs/` — an offline preview until the complete mirror is generated
- `tools/vendor_xgen_docs.sh` — mirrors every XGen v1.4.1 page and page asset
- `tools/localize_xgen_docs.py` — converts XGen documentation links to local links
- `tools/validate_xgen_docs.py` — checks chapter completeness and broken links
- `tools/xgen-v1.4.1-pages.txt` — the required 17-page completeness manifest
- `.github/workflows/deploy-pages.yml` — builds and deploys the complete static site
- `CNAME` — configures `www.cocopie.ai`
- `.nojekyll` — disables Jekyll processing

## Documentation completeness

The deployment process mirrors and verifies all 17 XGen v1.4.1 sections:

1. About
2. What's New
3. Introduction
4. Installation Overview
5. Installing on a Single Machine
6. Installing on Multiple Machines
7. Quick Start
8. XGen Usage
9. Device Lab Usage
10. XGen Web UI Usage
11. Results
12. Monitor
13. FAQ
14. Supported Operators
15. Dataset Preparation
16. API Documentation
17. Customized Model Sample

The mirror includes the original HTML content, code examples, images, CSS, JavaScript, and the MkDocs search index. The validator stops deployment if a required chapter is absent, if a local resource link is broken, or if an external `xgen.cocopie.ai` documentation URL remains.

## Publish with GitHub Pages

1. Copy this folder into the root of a GitHub repository.
2. Commit and push to the `main` branch.
3. Open **Settings → Pages** in GitHub.
4. Under **Build and deployment**, choose **GitHub Actions** as the source.
5. Open the **Actions** tab and run **Deploy CoCoPIE website**, or push another commit.

The workflow creates `_site/`, adds the complete local XGen documentation under `_site/docs/`, validates it, and deploys the artifact. Visitors read the documentation from the CoCoPIE GitHub Pages site; the published pages do not send them to the external XGen documentation website.

## Make the repository itself fully self-contained

The first GitHub Pages deployment can build the complete documentation snapshot automatically. To also store that full snapshot directly in the repository, run this once on a computer with internet access:

```bash
bash tools/vendor_xgen_docs.sh docs
git add docs
git commit -m "Vendor complete XGen v1.4.1 documentation"
git push
```

After the generated `docs/.xgen-full-mirror` marker is committed, future deployments validate and use the committed local copy without downloading the documentation again.

## Preview locally

Before generating the full mirror, the bundled `docs/` directory provides a lightweight preview:

```bash
python3 -m http.server 8000
```

Open `http://localhost:8000`.

After running `bash tools/vendor_xgen_docs.sh docs`, the same command serves the complete documentation locally.

## Custom domain

The package contains a `CNAME` file with:

```text
www.cocopie.ai
```

Set the DNS `www` CNAME record to `<YOUR-GITHUB-USERNAME>.github.io`, enter `www.cocopie.ai` under **Settings → Pages**, and enable **Enforce HTTPS** after verification.
