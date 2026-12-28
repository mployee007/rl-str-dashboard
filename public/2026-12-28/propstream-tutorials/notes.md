# Notes — PropStream Tutorials Research (raw working notes)

Date: 2026-12-28

## Search-engine situation
- Google: CAPTCHA ("/sorry/index") — blocked.
- DuckDuckGo (html + lite + curl): bot challenge ("select squares containing a duck").
- Bing (browser): loaded once, then served a **stale cached result set** on every subsequent nav/type — unreliable.
- Ecosia: Cloudflare "Just a moment..." challenge.
- SearXNG instances (searx.be, searx.tiekoetter.com, baresearch.org, priv.au): captcha / 429 / too-many-requests.
- Mojeek (curl): empty. Brave (curl): blocked; returned only a Tor link.
- **Workaround that worked:** YouTube's own search results page (renders fine in browser) + directly navigating PropStream's site. Bing's single successful load yielded the initial seed URLs.

## Seed URLs found (Bing first successful load)
- propstream.com, login.propstream.com, propwire.com, propstream.com/news/what-is-propstream, signup.propstream.com, reddit r/RealEstateTechnology thread, realestateskills.com/blog/propstream, bbb.org PropStream complaints, activate.propstream.com/code, theacademy.propstream.com/learn

## PropStream site map (from nav)
- Academy: propstream.com/propstream-academy
- Resource Library: Getting Started (/7-day-free-trial-getting-started), PropStream Pros, FAQ, Video Library (/resource-videos), Webinars (/webinars-training), Glossary, Lead List Definitions, General Blog, Investor Blog, Agent Blog, Latest Releases
- Help: propstream.com/help ; Help videos: propstream.com/propstream-help-video-library
- YouTube: youtube.com/c/PropStream

## Key extracted content
- Getting Started guide = 9 steps (verbatim captured). Skip tracing = PropStream Connect, free on Pro/Elite, $30/mo on Essentials. Dialer up to 150 calls/day. Direct mail from 57¢.
- Flagship video mocTpaOqBrg — 50:32, 11 chapters (captured verbatim).
- Video Library ~50 titles (captured).
- Academy course URLs + IDs (captured; e.g. 88 beginner, 85/86/84 packs, 146 outbound, 43/45/46 weekly webinars, 137 replays).
- Third-party YouTube list with views/lengths (captured from YouTube search).
- Real Estate Skills review: pricing $99/$199/$699 (annual $81/$165/$583), 50 free trial leads, buyer tool $70/mo add-on, ratings → 3.9/5, "cancelling takes a phone call," mobile app can't build lists.

## Channel stats
- PropStream YouTube: 510 videos, 22.5K subscribers.
- Company: 160M+ properties, founded 2006, owned by Stewart Information Services since 2021.

## Not verified / open
- Exact current price of the buyer-finding add-on (only "$70/mo" from one review).
- Whether skip-tracing tutorial content has been re-recorded post-Connect (older videos still rank).
- Docebo academy course pages are JS-rendered; individual course lesson listings not extracted.
