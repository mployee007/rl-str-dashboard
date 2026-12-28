# Working Notes — PropStream Tutorials Research

**Date:** 2026-12-28 · Companion to `summary.md`. Raw extraction detail and intermediate findings.

---

## A. Environment / access notes (why some extraction failed)

- `hermes` CLI lives at `/opt/hermes/bin/hermes`; `HERMES_HOME=/opt/data/profiles/researcher`. (Not relevant to this task but used earlier in-session.)
- **Search engines:** `curl` to DuckDuckGo (html + lite) returned empty. Google/Bing via the browser worked but **Bing normalized every "propstream"-containing query to the same ~10 evergreen brand results** — niche blog tutorials were hard to surface. A path-encoding trick: Bing wraps results in `https://www.bing.com/ck/a?...&u=a1<base64>`; decoding `u=a1…` yields the real URL.
- **YouTube:** search page works in the browser (extracted titles/channels/lengths/view counts + oEmbed verification). **Transcripts blocked** everywhere: yt-dlp → "Sign in to confirm you're not a bot"; youtube-transcript-api → RequestBlocked; ~15 transcript proxies/mirrors (r.jina.ai, youtubetotranscript, downsub, Tactiq, notegpt, cobalt, Invidious/Piped) → Cloudflare/403; InnerTube ANDROID_VR/IOS/WEB → LOGIN_REQUIRED. A workaround (load youtube.com home first, then watch page → "Show transcript" panel) surfaced once but is 4–6 calls/video and was budget-limited.
- **Reddit:** fully blocked (reddit.com, old.reddit, `.json`/`.rss`, redlib/teddit mirrors, CORS proxies all bot-blocked). Only one archived OP retrieved via Wayback.
- **propstream.com pages:** React/JS-heavy; raw curl returns consent-script noise. `https://r.jina.ai/<url>` gives clean readable text — used for the official pages.
- **The Academy LMS (`theacademy.propstream.com`)** is a Docebo SPA: `/learn` and course pages return only "Loading"/catalog shells to both HTTP and the headless browser → lesson-level contents not verifiable.

## B. Official workflow (the "how to use PropStream" loop)

Synthesized from PropStream's 9-step onboarding page + the official 28-min video chapters + third-party guides. This is the operationally consistent flow across all sources:

1. **Choose a market** (a state/county/city/ZIP you can work consistently).
2. **Build a lead list** — Search: State Search or filter by county/city/ZIP/APN. Stack filters (list stacking) to target motivated sellers. Two ways to build: manual filters, or **AI Search** (natural-language text/voice).
3. **Review & save** — My Properties → pick list → checkbox → Action → Add to Favorites.
4. **Analyze** — open a property → **Comps** (Comparable/Nearby Listings; keep to ≤6 months, same bed/bath/sqft, don't cross major roads) → analyze value/ARV; use the **AI Summary** button for comps/ARV; market-level via **Heat Map**; rehab/ADU calculators for cost.
5. **Skip trace** — get phones/emails for owners + corporate owners; ranked by likelihood, DNC/litigator flags. (Included with Connect: free on Pro/Elite, $30/mo add-on on Essentials.)
6. **Export + outreach** — export list to CSV; launch marketing campaigns (direct mail from 57¢, email, landing pages), Click-to-Dial / Dialer Campaigns (up to 150 calls/day) or push to BatchDialer.
7. **Track / repeat** — Lead Automator monitors list changes; re-run saved searches weekly; re-export.

**Data-freshness hierarchy (critical):** MLS data updates **daily**; **vacancy monthly**; **tax-assessor data yearly**; ownership can lag weeks–months. => "vacant" and equity/ownership-driven lists can be materially stale; verify before outreach. Non-disclosure states (TX, UT, ID, KS, LA, MS, MO, MT, NM, ND, WY, AK) lack public sale prices → comps there are estimates.

**Color legend (from MaximumPC guide):** green records = public record; blue records = MLS (MLS is generally more accurate; public-record comps usable if no MLS).

## C. "Work backward from profit" filtering method (GoliathData)

Instead of filtering by price and hoping, set your **max acquisition price first**, then stack condition/equity/owner filters:
- **Fix & flip:** target ~65% of ARV minus repairs; filters: 40%+ equity, code violations, absentee.
- **Rental:** cap-rate-derived max price, rent-to-price filters.
- **Wholesale:** 80%+ equity, absentee/distressed, trust/probate owners.
Export to CSV and re-run saved searches weekly; verify condition/equity against county records + site visits (public-record condition/equity data lags).

## D. Pricing detail (third-party synthesis)

| Tier | Monthly | Annual (~equivalent) |
|---|---|---|
| Essentials | $99 | ~$81/mo |
| Pro | $199 | ~$165/mo |
| Elite | $699 | ~$583/mo |

- Add-ons: **Connect $30/mo** (free skip trace, Click-to-Dial, Lead Automator, discounted mail), **Investor Outreach $70/mo** (buyer marketing), postcards from 57¢, letters 85¢, emails 2¢, deeds/mortgage docs $5, extra seats $30/mo.
- Decision point: **Essentials + Connect = $129** vs **Pro $199** → Pro cheaper once you skip-trace a few hundred records/month.
- Trial: 7 days + 50 leads; includes full access + 50 imports/exports; excludes Lead Automator; cancel-anytime (by phone).

## E. PropStream Intelligence / newer AI features (mentioned across sources)

- **PSI Assistant** (PropStream Intelligence assistant), **AI Search** (natural-language list building), **AI Summary button** (comps/ARV review), property-condition search, foreclosure-factor search. Academy course #129 covers the PSI assistant; Help Video Library has dedicated videos.

## F. Lead-list definitions (official, 21 types)

Assumable Mortgages · Auctions · Bank Owned (REO) · Bankruptcy (Ch.7/13 active) · Cash Buyers · Divorce · Failed Listings · Flippers · Free & Clear · High Equity (50%+ equity, <50% LTV, or $100K+ equity) · Liens · On Market · Pre-Foreclosures · Pre-Probate (deceased owner) · Senior Owners (25yr+ ownership, senior exemption, or reverse mortgage) · Tax Delinquency · Tired Landlords (non-owner-occ, 15yr+) · Upside Down (negative equity) · Vacant (USPS-flagged) · Vacant Land · Zombie (pre-foreclosure + vacant).
Source: https://www.propstream.com/propstream-lead-list-definitions

## G. Unverified / blocked items

- Academy lesson contents/durations (Docebo SPA/login).
- All YouTube transcripts.
- Reddit comment bodies.
- PropStream's own /pricing page content (used third-party figures instead).
- Onboarding Steps 1 and 8 bodies (media blocks only).
