# apexepoxy.com

Static one-page website for **Apex Epoxy Flooring** — Brookfield, WI.

## Files

| File | Purpose |
|---|---|
| `index.html` | The entire website (HTML + CSS + JS in one file) |
| `prep.jpg` | Step 1 — professional preparation |
| `basecoat.jpg` | Step 2 — base coat epoxy application |
| `chips.jpg` | Step 3 — chip distribution |
| `topcoat.jpg` | Step 4 — polyaspartic topcoat (also the hero image) |
| `robots.txt` / `sitemap.xml` | Search engine basics |
| `_headers` | Cloudflare Pages caching + security headers |

## Hosting

Deployed on **Cloudflare Pages**, connected to this GitHub repo.
Any commit pushed to the `main` branch redeploys the live site automatically.

## Editing content

Everything lives in `index.html`. Common edits:

- **Phone number** — search for `262` (appears in links and visible text)
- **Address** — search for `205 Bishops Way`
- **Pricing** — search for `EDIT YOUR PRICES HERE`. The cost estimator reads the
  same rates from the `data-rate` attributes further down, so update both.
- **Reviews** — search for `What Clients Say`
- **Stats bar** — search for `Year Coating Lifespan`

## To do before/after launch

- [ ] Replace placeholder pricing with real rates
- [ ] Replace placeholder testimonials with real customer reviews
- [ ] Verify the stats bar claims (5-star rated, no deposits required)
- [ ] Connect the quote form to a form handler (see comment above `<form>` in `index.html`)
- [ ] Swap the Step 1 photo (currently shows a Texas flag)
