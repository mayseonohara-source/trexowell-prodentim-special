# trexowell-prodentim-special

Presell cookie page for ProDentim — Trexowell affiliate funnel.

**Live URL:** https://mayseonohara-source.github.io/trexowell-prodentim-special/

## Purpose

Bridge page between Google Ads click and ProDentim's official sales site.
Sets affiliate cookie + UTM tracking, then redirects to the affiliate hoplink
on cookie consent acceptance.

## Files

- `index.html` — standalone HTML/CSS/JS presell (no build needed)
- `img/` — official product images (manufacturer-provided affiliate assets)

## Behavior

- Cookie consent overlay on load
- "Accept & Continue" → redirects to affiliate hoplink with tid parameter
- "Preferences" → closes modal, stays on page
- All CTA buttons throughout the page redirect to the same hoplink
- gclid/UTM parameters from inbound Google Ads are appended to outbound hoplink
  for ClickBank conversion reconciliation

## Affiliate

ClickBank affiliate: `mayse1`
Product: ProDentim (vendor `prodentim`)

## Editing

Edit `index.html` directly. No build step. Push to `main` and GitHub Pages
republishes in ~1 minute.
