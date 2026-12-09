# WarmZone — Dual-Zone Heated Mattress Pad & Bed Climate Guide (2027)

Static, zero-iframe 2027 hardware comparison and interactive dual-zone bed warmer matcher built for GitHub Pages (`https://danireviews.github.io/heated-mattress-pad-dual-guide/`).

## Verified 2027 Models Covered

- **Beautyrest Heated Cotton Mattress Pad** — Electric low-EMF Secure Comfort wiring, dual-zone controllers (Queen/King/Cal King), 20 heat settings, 10-hour auto shut-off, deep 18–21 inch pocket depth, machine-washable cotton top.
- **Sunbeam Restful Quilted Heated Pad** — Quilted electric wire polyester top, dual-zone controllers (Queen+), 12 heat settings, 1–12 hour programmable auto shut-off timer, fits up to 18 inches deep, machine washable and dryer safe.
- **BedJet 3 Dual Zone Climate System** — Forced-air heating and active cooling (66°F–104°F) via Cloud Sheet, zero wires or water inside the bed, fits any mattress depth (6 inches under-bed height), Wi-Fi/BT Biorhythm schedules.
- **Chilipad Dock Pro (Sleepme)** — Active circulating hydro-cooling and high heat (55°F–115°F), split dual-zone option, fits mattresses up to 20 inches deep, Wi-Fi Sleepme app and Warm Awake alarms.

## Architecture

- Pure static HTML, CSS, and progressive-enhancement ES modules (`dist/` output with zero iframes).
- Four pre-rendered SEO pages: `index.html`, `compare.html`, `buying-guide.html`, and `disclosure.html`, plus `robots.txt` and `sitemap.xml`.
- Structured JSON-LD (`WebSite`, `Article`, `ItemList`, `FAQPage`, and `BreadcrumbList`).
- Amazon Associates tracking ID is injected exclusively at build time through the `AMAZON_AFFILIATE_TAG` environment variable and never hardcoded in repository source files.

## Local Verification & Build

```bash
npm test
npm run build
```

Set `AMAZON_AFFILIATE_TAG` and `SITE_URL` in GitHub Actions repository variables to deploy automatically via `.github/workflows/deploy.yml`.
