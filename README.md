# wgvcoupons.us — Wegovy Coupons (static site)

Independent savings guide for Wegovy coupons, savings card, GoodRx and
self-pay prices. Prices come from official sources only (NovoCare first,
CMS / TrumpRx.gov for government routes, FDA for safety) — never from
coupon aggregators.

The site will go live on the custom domain **wgvcoupons.us**
(`CNAME` file at the repo root) — not on a github.io address.

## Pages

| Page | File | Keyword volume |
|---|---|---|
| Hub — Wegovy Coupons | `index.html` (the domain root, wgvcoupons.us) | 118,300 |
| Savings Card | `wegovy-savings-card/index.html` | 47,400 |
| GoodRx | `goodrx-coupon-for-wegovy/index.html` | 10,800 |
| Without Insurance | `wegovy-coupon-without-insurance/index.html` | 5,400 |

`drafts/` holds the full original Markdown drafts the pages were built
from (they still contain the internal [VERIFY BEFORE PUBLISH] blocks,
linking notes and verification logs — those are source material, not
published pages).

## Trust pages

| Page | File |
|---|---|
| About | `about/index.html` |
| How We Check Prices | `how-we-check-prices/index.html` |
| Medical Review Policy | `medical-review-policy/index.html` |
| Corrections | `corrections/index.html` |
| Disclaimer | `disclaimer/index.html` |

Sources in `wegovy-site-build/trust/`; built by the same `build.py` so a
rebuild keeps them. No FAQ schema on trust pages (they have no FAQs).
Author byline is the team, by owner decision (Dec 3, 2026): "By the
wgvcoupons.us team" — never an invented person, never a stock-photo author.
The site is an independent informational website; it claims no clinician
review and carries no "not yet reviewed" line.

## Design

Emerald & Cream (owner-picked): Deep Green `#123F31`, Emerald `#047857`,
Cream `#FBF8F1`, Gold `#B7791F` (savings figures only), Ink `#1C2A22`.
Georgia serif headlines, system sans body. One shared stylesheet:
`assets/style.css`. No JavaScript, no tracking, no popups, no countdowns.

## Status: LIVE — launched December 3, 2026

- GitHub Pages enabled December 3, 2026 (Deploy from branch `main`, `/` root).
- The `noindex` meta tags and the DRAFT banner were removed at launch;
  all 9 pages are indexable. `robots.txt` allows all + lists the sitemap.
- Custom domain `wgvcoupons.us` is configured via the `CNAME` file; DNS
  on the registrar must point at GitHub Pages IPs (185.199.108/109/110/
  111.153) with `www` CNAME to `mcdonaldsguides.github.io` before the
  domain serves.
- Remaining calendar items: TRICARE paragraph retire (Dec 8, 2026),
  NovoCare re-check (Jan 1, 2027), Medicaid 8-state re-check at publish.

## Preview locally

```bash
cd wegovy-site
python3 -m http.server 8000
# open http://localhost:8000/
```

## Launch checklist (owner) — done December 3, 2026 except DNS

1. ~~Review the 4 pages and clear every draft's verify items.~~ Done — all 4 review rounds + live checks (PAP, GoodRx drug page ZIP 10001, Sept 2026 terms, TrumpRx, Medicaid) complete Dec 3, 2026.
2. ~~Confirm the team byline and the medical-review wording.~~ Done — "By the wgvcoupons.us team", no clinician review claimed.
3. ~~Enable GitHub Pages.~~ Done Dec 3, 2026 via the Pages API.
4. ~~Verify the custom domain `wgvcoupons.us`.~~ Configured via `CNAME`; GitHub verifies it once DNS points at GitHub Pages.
5. **Set DNS on the registrar (owner step):** A records 185.199.108.153 / 185.199.109.153 / 185.199.110.153 / 185.199.111.153, `www` CNAME to `mcdonaldsguides.github.io`. Remove the registrar's current A records (198.18.87.167/168) first.
6. ~~Remove the `noindex` meta tags and the DRAFT banner.~~ Done at launch.
