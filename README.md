# Headwaters

An organizing project on Colorado water and energy — the Colorado River compact, Denver Water's
local drought, and Xcel's rate cases, framed as one structural argument with three distinct axes
of exposure (see [`explainers/three-axes.html`](explainers/three-axes.html)).

Renamed from "Watershed"; the earlier Substack-monetization track is canceled. Current build is
**organizing-formations-first**: this site exists to arm people already organizing, not to build
an audience first and organize second.

## Site structure

Plain static HTML/CSS, no build step, no framework — matches the "no backend for first launch"
decision in the source research (`docs/research/`). Deployable as-is from GitHub Pages.

```
index.html                    landing page, urgent-campaign banner, four-stream nav
dashboard.html                live crisis dashboard (Colorado River / Denver Water / Xcel)
explainers.html               structural explainers index
explainers/three-axes.html    "Colorado won the water fight and lost the water"
explainers/rate-case-cost.html "What a $157 million rate cut still costs you"
organizer-library.html        comment templates, one-pagers, contact sheet
campaigns.html                deadline tracker + per-campaign detail
assets/style.css              shared stylesheet (no dependencies)
docs/research/                source briefings this content is built from
```

## Preview locally

No build step — open `index.html` directly, or serve the folder:

```bash
python -m http.server 8000
# → http://localhost:8000
```

## Before publishing

These are flagged inline on the relevant pages (search `TODO`) but collected here so nothing
ships by accident:

- **Boulder franchise opt-out status is unverified.** `organizer-library.html` and
  `campaigns.html` both flag this explicitly — don't remove the "unverified" framing until
  confirmed against Boulder Reporting Lab / Boulder County Clerk records.
- **Contact sheet is incomplete.** Boulder City Council, Denver Water board, Denver DSA, and
  Boulder energy-democracy contacts are all placeholder TODOs in `organizer-library.html` — no
  names or emails were fabricated; they need to be filled in from a real source before this page
  is useful for routing.
- **Custom domain, if any, is undecided.** Per the source research: decide before generating
  internal links, since they're currently root-relative (`/`) and assume the site is served from
  a domain root either way (works for both a custom domain and a `username.github.io/headwaters`
  path, but confirm before wiring anything that assumes one or the other).
- **Data freshness.** `dashboard.html` is a static snapshot as of September 1, 2026, not a live
  feed — it needs a periodic manual or scripted rebuild against the sources listed at the bottom
  of that page.

## Deploy

Not yet pushed to GitHub / GitHub Pages — confirm the target GitHub account, repo visibility, and
custom domain (if any) before publishing, since this is public-facing advocacy content.
