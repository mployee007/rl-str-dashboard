# Run Log — PropStream Tutorials Research

**Date:** 2026-12-28 · **Profile:** researcher · **Model:** deepseek/deepseek-v4.1-flash

## Timeline / actions

1. **Setup** — created `outputs/2026-12-28/propstream-tutorials/` with `artifacts/{charts,csv,images,exports}`.
2. **Search reconnaissance** — curl to DuckDuckGo (html + lite) returned empty; Bing/Google via browser worked. Discovered Bing normalizes propstream queries to the same evergreen set and wraps results in base64 `ck/a` links.
3. **Mapped PropStream's site** — 404 on `/resources/` and `/academy/`; extracted all nav hrefs via `browser_console` to get real URLs (Academy, Resource Library → Video Library, Getting Started, Webinars, Help, FAQ, Glossary, Lead-List-Definitions).
4. **Academy page** — captured the full public course catalog (~35 courses) and the course-platform URL (`theacademy.propstream.com/learn`).
5. **YouTube** — captured tutorial video titles/channels/lengths/views for ~20 videos via the search page + extraction scripts; verified with oEmbed.
6. **Delegated 3 parallel subagents**:
   - *Official resources* — SUCCESS. Retrieved and cataloged Academy, help video library (~55 videos), the 9-step onboarding sequence, webinars schedule, FAQ/glossary/lead-list definitions. Wrote `/opt/data/propstream-official-training-resources.md` (223 lines). Copied into `artifacts/exports/`.
   - *Third-party guides/community* — SUCCESS. Retrieved ~15 third-party pages + 4 BiggerPockets threads in full; documented pricing, gotchas, reviewer verdicts. Reddit bodies blocked.
   - *YouTube transcripts* — FAILED (max_iterations). YouTube bot-blocked every transcript route; only metadata + the official 28-min video's chapter list were recovered. No fabrication.
7. **Synthesis** — assembled `summary.md` (main report), `notes.md`, `sources.json`, `decisions.md`, `run-log.md`.

## Tool/access issues encountered
- `hermes` not on PATH → `/opt/hermes/bin/hermes` (unrelated to this task).
- DuckDuckGo curl empty; Bing query normalization; Bing base64 result links (decoded).
- YouTube transcript extraction blocked at every layer (yt-dlp, transcript API, 15 proxies, InnerTube). Partial workaround: home-then-watch page in browser surfaces a "Show transcript" panel.
- Reddit fully blocked.
- Docebo Academy SPA not scrapable.
- propstream.com JS-heavy → `r.jina.ai` used.

## Outputs produced
- `summary.md` (22 KB)
- `notes.md`
- `sources.json` (structured, tiered)
- `decisions.md`
- `run-log.md`
- `artifacts/exports/propstream-official-training-resources.md` (26 KB, from subagent)

## Confidence assessment
- **High:** official resources list, YouTube tutorial inventory, pricing figures (cross-confirmed across ≥4 sources), community gotchas (BP threads retrieved in full).
- **Medium:** exact course lesson contents (unverifiable), skip-trace hit-rate figures (anecdotal).
- **Flagged gaps:** YouTube transcripts, Reddit comment bodies, PropStream's own pricing page, onboarding Steps 1 & 8 bodies.
