# Website launch checklist

What the website must have from its first version, so none of it has to be added later. Then what to do on launch day, and what to keep doing. Each item links to the note that explains why. Tick an item only when it is true on the live site.

## Build in from day one

**Rendering and crawling**
- [ ] Public pages are static HTML. No text or number appears only after JavaScript runs. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] A build check fetches every public page without JavaScript and fails if the answer text is missing. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The build generates `robots.txt` and `sitemap.xml` from the list of public pages. App routes stay out of the index; AI search crawlers are allowed on public pages. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)

**Page structure**
- [ ] A section template: question heading → a short answer that stands on its own (required field) → detail. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] A comparison component that renders a real HTML `<table>`. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] Question headings, follow-ups included. The cost question is answered without a price (no-prices rule). → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)

**Figures and dates**
- [ ] One figures file: every figure has a value, a source link and a date. Pages read from it and show the source and date. The build fails on a figure without a source or date. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] The build warns when a figure is older than the refresh period. → [content_freshness_and_refresh_cadence](../website/discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md)
- [ ] Published and last-updated dates appear on every content page, filled in automatically; `dateModified` updates when the content changes. → [structured_data_faqpage_and_article_schema](../website/discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md)

**Generated metadata**
- [ ] The build generates Article + FAQPage JSON-LD from the page's own content, with the same dates as the page. → [structured_data_faqpage_and_article_schema](../website/discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md)
- [ ] The canonical description lives in one config value. The meta description, Organization schema, footer and About section all read it from there. → [one_canonical_description_everywhere](../website/discoverability_seo_and_aeo/one_canonical_description_everywhere.md)

**Measurement**
- [ ] Public-page analytics record the referring site of each visit (chosen with student-data rules in mind). → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] A prompt log is ready to fill: date, engine, prompt, sites cited, our position, inline or footnote. → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)

## At launch

- [ ] The site is registered in Bing Webmaster Tools and Google Search Console, with the sitemap submitted. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The website URL is set on the WePrepare GitHub org. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The canonical description is used on the GitHub org, LinkedIn and the pitch deck. → [one_canonical_description_everywhere](../website/discoverability_seo_and_aeo/one_canonical_description_everywhere.md)
- [ ] Baseline logged: the fixed prompt set in all three engines. → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] The refresh has an owner, a schedule and a written runbook. → [content_freshness_and_refresh_cadence](../website/discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md)

## Keep doing after launch

- [ ] Monthly: the same prompts in each engine, one line per engine; referrals and searches for our name watched. → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] On each refresh: every figure re-measured, tables updated, one new external source added. → [content_freshness_and_refresh_cadence](../website/discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md)
- [ ] Server logs checked: which crawlers fetch the pages, and whether they get the content. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
