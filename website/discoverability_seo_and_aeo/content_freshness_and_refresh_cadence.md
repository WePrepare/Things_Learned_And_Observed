# Content freshness: refresh quarterly, with new numbers, not just new dates

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** after launch · **Sources:** [S001](../../SOURCES.md#s001) · **Updated:** 2026-12-06

## What the sources say

**S001:**
- AirOps 2026 (quoted by S001; unverified): pages not refreshed every quarter are 3× more likely to lose AI citations.
- **Perplexity is the strictest on freshness.**
  - Its answers often open with "As of <month year>…".
  - For hot topics it prefers sources updated in the last 30–60 days.
  - A page dated 2026 that carries a 2024 statistic is "filtered at judgment". Update the statistic or remove it.
- **The cadence the article proposes:**
  - Months 1–2: ship the structure (answer blocks, tables, schema).
  - Month 3: refresh the numbers and add one new external source.
  - Monthly: probe 10 prompts in each engine (see [measuring_ai_search_citations.md](measuring_ai_search_citations.md)).
- **When citation share drops about 2 months after shipping**, the cause "is almost always freshness — not structure". Re-publish with an updated table and date.
- **How long until a page is cited:**
  - Days for hot topics.
  - 2–4 weeks for structural fixes to be reindexed.
  - High-authority domains are picked up faster.
  - Publishing a second page in a cluster lifts the first.
- **The vendor's fix across many companies:** one centrally owned refresh cadence, one shared table template and one quarterly refresh runbook.

## What it means for WePrepare

- Freshness is an ongoing job, not a launch task. It needs an owner and a date on the calendar from the day the site ships.
- **Re-measure, don't just re-date.** Our product numbers (latency, coverage, counts) change as modules change. Changing the date without re-measuring the number is the "2024 stat on a 2026 page" failure S001 warns about. The method in `performance_evaluation.md` reproduces our numbers.

## Do this

- [ ] Write a quarterly refresh runbook: re-measure every number, update the tables, bump `dateModified`, add one new external source.
- [ ] Name an owner for the refresh when the site ships.

## Open questions

- None yet.
