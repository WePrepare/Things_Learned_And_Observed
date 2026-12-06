# Structured data: FAQPage and Article schema, matching what is visible

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S001](../../SOURCES.md#s001) · **Updated:** 2026-12-06

## What the sources say

**S001:**
- Add FAQPage and Article schema that reflect only what is visible on the page: "Not decorative."
- Perplexity weights a page more when its schema matches the question shape of the H2s.
- For Google AI Overviews, the content shape that wins is FAQPage + HowTo.
- BrightEdge 2025 (quoted by S001; unverified): 93% of AI-cited pages carry structured data.
- Show `datePublished` and `dateModified` on the page. "A stale date is a silent block, not a ranking drop."

## What it means for WePrepare

- The schema must say exactly what the page says. If the two drift apart, the schema becomes a liability, not a signal.
- Generate the schema from the same content as the visible page, so it can never drift. A second, hand-copied version will fall behind, the same failure as our drifting TODO copies.
- **Our caution (to verify):** in 2023 Google limited FAQ rich results to well-known government and health sites. FAQPage markup is still valid, but it will probably not earn us Google rich results. Per S001, the reason to add it is the AI engines.

## Do this

- [ ] Generate Article + FAQPage JSON-LD from the page's own content, never by hand.
- [ ] Show the published and modified dates on every content page, matching the schema.

## Open questions

- Check Google's current FAQ rich-result policy at build time.
- S001 does not mention Organization schema. Add it here if a later source covers it.
