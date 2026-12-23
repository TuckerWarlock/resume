# Personal resume published via GitHub Pages.

🌐 **Live site:** https://tuckerwarlock.github.io/resume/

## Structure

```
index.html          # Resume content
style.css           # Stylesheet
scripts/
  export-pdf.js     # Puppeteer script for PDF generation
.github/workflows/
  pages.yml         # Export PDF and deploy to GitHub Pages on push to main
package.json        # Pinned Puppeteer version
```

## GitHub Pages

The site deploys automatically on every push to `main` via the `pages.yml` workflow.

## PDF Export

`pages.yml` also generates `resume.pdf` with headless Chromium (Puppeteer) and publishes it with the site: https://tuckerwarlock.github.io/resume/resume.pdf

## Local Development

Open `index.html` directly in a browser — no build step required.

To generate the PDF locally:

```bash
npm ci
node scripts/export-pdf.js
```
