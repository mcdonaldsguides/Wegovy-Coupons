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

## Status: DRAFT — not live

- GitHub Pages is **not** enabled yet and there is **no live site**.
  Pages enablement + custom-domain verification is a separate step
  after this push.
- Every page carries `<meta name="robots" content="noindex, nofollow">`
  until launch, so the draft is not indexed.
- Each draft still has [VERIFY BEFORE PUBLISH] items to clear
  (author/reviewer real names, live GoodRx drug page, Jan 1 2027
  NovoCare re-check, and more — see the top of each file in `drafts/`).

## Preview locally

```bash
cd wegovy-site
python3 -m http.server 8000
# open http://localhost:8000/
```

## Launch checklist (owner)

1. Review the 4 pages and clear every draft's verify items.
2. Confirm the team byline and the medical-review wording (no clinician review is claimed).
3. Enable GitHub Pages (Settings → Pages → Deploy from branch `main`, `/` root).
4. Verify the custom domain `wgvcoupons.us` in Pages settings.
5. Set DNS on the registrar: A records to GitHub Pages IPs (and remove
   any conflicting records) so `wgvcoupons.us` points at GitHub Pages.
6. Remove the `noindex` meta tags and the DRAFT banner at launch.
