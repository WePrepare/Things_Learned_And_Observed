# Structured data: FAQPage and Article schema, matching what is visible

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S001](../../SOURCES.md#s001), [S003](../../SOURCES.md#s003), [S006](../../SOURCES.md#s006), [S011](../../SOURCES.md#s011), [S016](../../SOURCES.md#s016) · **Updated:** 2026-12-06

## What to learn

- **Add Article and FAQPage structured data (JSON-LD) that says exactly what the page shows, never more.** S001: "Not decorative." (S001)
- **Match the schema to the page's question headings.** Perplexity weights a page more when they match. (S001)
- **Build the FAQ for people and parsers at once.** Use real questions with short prose answers on the page, then matching FAQPage schema. Engines discount markup that describes questions the page doesn't show. (S003)
- **Markup and named authors make a page verifiable.** A page with no Organization, Article, Person or FAQ markup, no named author with credentials, and no visible updated date "looks unverifiable to a retrieval system". (S006)
- **What each schema tells the model.** Structured data lets a model pull out entities, relationships and claims with more confidence than unstructured HTML. (S011)
  - **Organization:** the brand name, URL, logo and social profiles.
  - **Article:** the author, date and headline.
  - **FAQPage:** direct answers that can be quoted word for word.
  - **HowTo:** steps.
  - **BreadcrumbList:** where the page sits in the site. (S016)
- **Schema helps Google parse; it must not try to trick it.** It isn't required for AI Overviews, but it's recommended for SEO and helps non-Google engines. Validate it with Google's Rich Results Test. (S016)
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
- [ ] **Every content page names its author** (one of the co-founders) with a one-line credential, as Person schema. Organization schema comes from the canonical description's config (see [one_canonical_description_everywhere](one_canonical_description_everywhere.md)).
- [ ] **BreadcrumbList schema generated from the site structure.** The build validates every page's JSON-LD: it must parse, use known types, and match the visible content. Spot-check in the Rich Results Test before launch.
- [ ] **Organization schema lists our official profiles** (GitHub org, LinkedIn, and others as they exist) through `sameAs`, alongside the name, URL and logo. Every profile is generated from the same config.

## Open questions

- Check Google's current FAQ rich-result policy at build time.
