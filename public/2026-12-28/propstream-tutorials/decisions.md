# Decisions Log — PropStream Tutorials Research

**Date:** 2026-12-28

## Scope decisions
1. **Interpreted "tutorials on using PropStream" broadly** — covering three tiers: (a) PropStream's own official training, (b) third-party video tutorials, (c) third-party written guides + community threads. Rationale: "tutorials" alone could mean only how-to content, but a research deliverable is more useful with the official learning paths and the practitioner caveats included.
2. **Included a synthesized beginner workflow** because the raw tutorial list is only useful with the "how do I actually start" path extracted from the sources.
3. **Included pricing context** briefly — several tutorial/review sources tie "should I learn this" to cost, and it aids the decision to commit.

## Source-selection decisions
4. **Prioritized PropStream's own resources** as tier 1 (Academy, help video library, 9-step onboarding). These are authoritative and free.
5. **YouTube ranked by relevance + views**, mixing official and independent creators (Austin Rutherford ~81K views, Invest with Ced, Jacob Blank, Biz Matthew, REtipster, etc.).
6. **Flagged affiliate-only pages** (`retipster.com/propstream` is an affiliate landing page, not a tutorial) to avoid presenting marketing as editorial.
7. **Community threads included despite extraction limits** because they carry the candid gotchas (pricing stacking, skip-trace accuracy, stale data) that official sources omit.

## Method decisions
8. **Delegated deep extraction to 3 parallel subagents** (official resources / YouTube / third-party+community) to keep intermediate data out of the main context and to run them concurrently. Each was instructed to report only what it actually retrieved and cite URLs.
9. **Used `r.jina.ai` for JS-heavy propstream.com pages** after raw curl returned only consent-script noise.
10. **Decoded Bing's `ck/a` base64 result links** to recover real result URLs.
11. **Did not fabricate** transcripts, quotes, or course contents where access was blocked — gaps are explicitly flagged instead.

## Explicitly out of scope
- Actually signing up for / logging into PropStream (no account).
- Comparing PropStream head-to-head against every competitor (Reonomy, BatchLeads, Privy, DataTree, PropertyRadar) — mentioned where sources did so, not researched independently.
- Spanish-language resources beyond noting they exist.
