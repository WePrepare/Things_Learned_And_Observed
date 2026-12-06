# Website launch checklist

Every action the notes call for, in the order we would do them. Each item links to the note that explains why. Tick an item only when it is true on the live site.

## Build

- [ ] Public pages are static HTML. No text or number appears only after JavaScript runs. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] Every public page has been fetched without JavaScript (`curl`), and the answer text is in the response. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] `robots.txt` and `sitemap.xml` ship. Public pages are in the sitemap; app routes stay out of the index; AI search crawlers are allowed on public pages. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] Each section opens with a 40–60 word answer that stands alone. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] Every comparison is an HTML `<table>`. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] Every number has a source and a date next to it, our own measured numbers included. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] H2s are the questions people ask. The cost question is answered without a price (no-prices rule). → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] Article + FAQPage JSON-LD is generated from the page's own content, never by hand. → [structured_data_faqpage_and_article_schema](../website/discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md)
- [ ] Published and modified dates are visible on every content page and match the schema. → [structured_data_faqpage_and_article_schema](../website/discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md)
- [ ] One canonical description of WePrepare is used word for word everywhere. → [one_canonical_description_everywhere](../website/discoverability_seo_and_aeo/one_canonical_description_everywhere.md)

## Launch day

- [ ] The site is registered in Bing Webmaster Tools and Google Search Console, with the sitemap submitted. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The website URL is set on the WePrepare GitHub org. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] Baseline logged: 10 prompts × 3 engines. → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] An owner is named for the quarterly refresh. → [content_freshness_and_refresh_cadence](../website/discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md)

## After launch

- [ ] Monthly: the same 10 prompts × 3 engines, one line per engine; perplexity.ai referrals and branded search tracked. → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] Quarterly: every number re-measured, tables updated, `dateModified` bumped, one new external source added. → [content_freshness_and_refresh_cadence](../website/discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md)
