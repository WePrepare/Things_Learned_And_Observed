# Structured data: FAQPage and Article schema, matching what is visible

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S001](../../SOURCES.md#s001), [S003](../../SOURCES.md#s003) · **Updated:** 2026-12-06

## What to learn

- **Add Article and FAQPage structured data (JSON-LD) that says exactly what the page shows, never more.** S001: "Not decorative." (S001)
- **Match the schema to the page's question headings.** Perplexity weights a page more when they match. (S001)
- **Build the FAQ for people and parsers at once.** Use real questions with short prose answers on the page, then matching FAQPage schema. Engines discount markup that describes questions the page doesn't show. (S003)
- **For Google AI Overviews, use FAQPage and HowTo markup.** (S001)
- **Show the published and last-updated dates on the page.** A stale date quietly keeps a page from being cited. S001: "a silent block, not a ranking drop." (S001)

## How it applies to WePrepare

- The schema must say exactly what the page says. If the two drift apart, the schema becomes a liability, not a signal.
- Generate the schema from the same content as the visible page, so it can never drift. A second, hand-copied version will fall behind, the same failure as our drifting TODO copies.
- **Our caution (to check at build):** in 2023 Google limited FAQ rich results to well-known government and health sites. FAQPage markup is still valid, but it will probably not earn us Google rich results. The reason to add it is the AI engines.

## Build in from day one

- [ ] **The build generates Article + FAQPage JSON-LD** from the page's own content, never by hand.
- [ ] **Every content page shows its published and last-updated dates.**
  - The dates are filled in automatically from the content's history, never typed.
  - The schema carries the same values.

## Open questions

- Check Google's current FAQ rich-result policy at build time.
- S001 does not mention Organization schema. Add it here if a later source covers it.
