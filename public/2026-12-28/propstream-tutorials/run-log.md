# Run Log — PropStream Tutorials Research

Date: 2026-12-28
Session: propstream-tutorials
Agent profile: researcher

## Steps
1. todo list initialized (4 items).
2. Attempted DuckDuckGo HTML in browser -> minimal DOM (bot-blocked).
3. curl lite.duckduckgo.com -> duck captcha challenge.
4. browser Bing search "propstream tutorial how to use" -> loaded; extracted seed URLs
   (propstream.com, realestateskills.com/blog/propstream, theacademy.propstream.com/learn, reddit, bbb).
5. Bing subsequent queries -> stale cached DOM; unusable. Pivoted.
6. curl Mojeek -> empty; curl Brave -> blocked; curl SearXNG instances -> captcha/429. Pivoted.
7. browser Google -> /sorry CAPTCHA. Pivoted.
8. browser PropStream site:
   - /news (blog + full nav) -> mapped Resource Library URLs.
   - /propstream-academy -> course names + links.
   - /7-day-free-trial-getting-started -> full 9-step guide text captured.
   - /resource-videos -> ~50 video titles captured.
9. browser YouTube:
   - /c/PropStream/videos -> channel stats (510 vids, 22.5K subs), official tutorial titles.
   - /c/PropStream/videos Popular tab -> top official videos.
   - search "propstream tutorial how to use" -> 14 third-party tutorials w/ views+channels+URLs.
   - targeted search -> flagship video mocTpaOqBrg + 11 chapters captured.
10. Extracted academy course URLs/IDs via console.
11. Created output structure outputs/2026-12-28/propstream-tutorials/.
12. Wrote summary.md, notes.md, sources.json, decisions.md, run-log.md.
13. Deliverable summary prepared for Discord reply.

## Tooling notes / friction
- Browser session cached Bing DOM across navigations (queries didn't refresh) — avoid relying on
  Bing-in-browser for multi-query work here.
- Docebo academy (/learn) is a JS SPA; page snapshot returned empty — course data obtained from
  the marketing page instead.

## Outcome
Comprehensive, source-cited guide to PropStream tutorials produced (see summary.md).
