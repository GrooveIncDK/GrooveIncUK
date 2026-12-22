# GrooveIncUK

Source for the Groove Inc public website, published via GitHub Pages at **www.grooveinc.uk** (see `CNAME`).

## Structure

Flat static site — no build step, no framework. Each top-level `.html` file is a page:

- `index.html` — home page
- `document.html`, `solutions.html`, `journey.html`, `contact.html` — main site pages
- `terms.html`, `privacy.html` — legal pages
- `security-audit.html` — security audit page
- `robots.txt`, `sitemap.xml` — crawler/SEO config
- `assets/css/site.css`, `assets/js/site.js` — shared stylesheet and script for the main site
- `images/` — main site image assets

## CFC/

`CFC/` is a self-contained landing-page mock-up for the Circular Futures Collective project (hand-off content, mirrored from the CFC Notion site, for the CFC team to take over). It has its own nav, stylesheet and images and does not share assets with the main site:

- `CFC/index.html`, `about.html`, `pilot.html`, `team.html`, `partner.html`, `updates.html`, `get-involved.html` — the 7 CFC pages
- `CFC/assets/css/cfc.css` — CFC-only stylesheet
- `CFC/assets/images/` — CFC-only image assets (banner, process icons, team photos, logo)

Intended to be served at `www.grooveinc.uk/CFC/` once pushed.
