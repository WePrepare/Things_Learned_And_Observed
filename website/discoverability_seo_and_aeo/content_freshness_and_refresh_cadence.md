# Content freshness: refresh on a schedule, with new figures, not just new dates

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** after launch · **Sources:** [S001](../../SOURCES.md#s001), [S003](../../SOURCES.md#s003), [S011](../../SOURCES.md#s011), [S016](../../SOURCES.md#s016) · **Updated:** 2026-12-06

## What to learn

- **AI engines prefer recently updated sources, Perplexity most of all.** Pages left alone lose citations over time. (S001)
- **A new date on old figures gets caught.** Update the figure or remove it. (S001)
- **Refresh on a schedule.** S001 suggests every quarter, sooner for fast-moving topics. Each refresh: (S001)
  - Update the figures and the tables.
  - Bump the modified date.
  - Add one new external source.
- **S011 splits freshness in two:** publish new pieces steadily (it suggests two to four a month), and refresh cornerstone pages every six to twelve months with new data and examples. That is slower than S001's quarterly refresh of figures. Read the two together: figures quarterly, cornerstone pages rewritten less often. (S011)
- **The sources agree that quarterly is the minimum.** S003 adds that fast-moving topics need refreshing within weeks, and that the dates must be visible on the page, not only in the sitemap. (S003)
- **Work in this order:** (S001)
  - First, ship the structure: answer blocks, tables, schema.
  - Then refresh on the schedule.
  - Probe the engines every month (see [measuring_ai_search_citations.md](measuring_ai_search_citations.md)).
- **If citations drop a couple of months after launch, suspect staleness before structure.** Re-publish with updated tables and a new date. (S001)
- **Pickup takes time.** (S001)
  - Days for a topic that is in the news.
  - Weeks for structural fixes to be re-read.
  - A second page on a related topic helps the first.
  - For Google AI Overviews, S016's expectation: a refreshed page already on the first two results pages can appear in a few weeks; a new cluster takes a couple of months, with reviews and internal links. (S016)
- **Treat refreshes as maintenance with one owner,** one shared table template and one written runbook, not as one-off edits. (S001)

## How it applies to WePrepare

- Freshness is an ongoing job, not a launch task. It needs an owner and a date on the calendar from the day the site ships.
- **Re-measure, don't just re-date.** Our product figures (latency, coverage, counts) change as modules change. Changing the date without re-measuring is exactly the stale-figure failure above. The method in `performance_evaluation.md` reproduces our numbers.

## Build in from day one

- [ ] **Make a refresh cheap.** Every figure comes from the one figures file (see [page_structure_that_ai_engines_quote.md](page_structure_that_ai_engines_quote.md)), so a refresh is one file and a rebuild.
- [ ] **The build flags stale figures.** It warns when a figure's date is older than the refresh period, so we find stale figures before an engine does.
- [ ] **`dateModified` updates by itself** whenever a page's content changes.

## At launch

- [ ] Name an owner and a schedule for the refresh, and write the refresh runbook.

## Keep doing after launch

- [ ] Each refresh: re-measure every figure, update the tables, add one new external source.

## Open questions

- None yet.
