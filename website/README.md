# Website

How people find WePrepare and what they see: the public pages, the app's UX, and how fast and accessible both are.

**Not here:** where the site is hosted → [deployment/](../deployment/). Sign-in → [security_and_privacy/](../security_and_privacy/). Positioning and messaging → [product_and_growth/](../product_and_growth/).

## Subtopics

| Folder | For |
|---|---|
| `discoverability_seo_and_aeo/` | Being found and cited: search engines and AI answer engines (ChatGPT, Perplexity, AI Overviews) |
| `landing_and_marketing_pages/` | What the public pages say and how they are laid out |
| `app_ux_patterns/` | Patterns inside the product: navigation, first screens, empty states, walkthroughs |
| `frontend_performance/` | Load time, bundle size, Core Web Vitals |
| `accessibility/` | Keyboard, screen readers, contrast, captions |

## Notes

### discoverability_seo_and_aeo/

| Note | In one line | Matters at |
|---|---|---|
| [aeo_builds_on_seo_fundamentals](discoverability_seo_and_aeo/aeo_builds_on_seo_fundamentals.md) | **Start here.** AI-search work is mostly good SEO plus three additions; the map of this folder | website build |
| [make_our_category_unmistakable_to_every_engine](discoverability_seo_and_aeo/make_our_category_unmistakable_to_every_engine.md) | Engines must classify us before they cite us; "AI interview" also means employer screening, so name our category plainly and say what we are not | website build, after launch |
| [how_perplexity_and_chatgpt_choose_what_to_cite](discoverability_seo_and_aeo/how_perplexity_and_chatgpt_choose_what_to_cite.md) | ChatGPT rewards authority and depth, Perplexity rewards fresh, short, sourced answers; measure them apart | website build, after launch |
| [page_structure_that_ai_engines_quote](discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md) | A short answer after each heading, tables for comparisons, one figures file with a source and date for every figure | website build |
| [technical_seo_basics_the_build_checks](discoverability_seo_and_aeo/technical_seo_basics_the_build_checks.md) | One H1, title/meta length, heading order, no orphans, canonicals, Core Web Vitals budget, all checked by the build; one version per page, for people | website build |
| [show_first_hand_experience_and_named_expertise](discoverability_seo_and_aeo/show_first_hand_experience_and_named_expertise.md) | Author blocks, real captioned screenshots, a public "How we measure" page, nothing gated; customer stories after pilots | website build |
| [llms_txt_and_machine_readable_files](discoverability_seo_and_aeo/llms_txt_and_machine_readable_files.md) | Generate `/llms.txt` from the canonical config; no `/pricing.md` (no-prices rule, now pushed against by three sources) | website build |
| [allow_ai_search_crawlers_decide_training_separately](discoverability_seo_and_aeo/allow_ai_search_crawlers_decide_training_separately.md) | OAI-SearchBot (search) vs GPTBot (training); robots.txt, CDN and firewall all let search crawlers in; Bing is not the ChatGPT check | website build, before deployment |
| [serve_html_not_javascript_to_ai_crawlers](discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md) | AI crawlers don't run JS; our shell is client-rendered, so public pages must be static HTML | website build, before deployment |
| [structured_data_faqpage_and_article_schema](discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md) | FAQPage + Article JSON-LD that matches the visible page, with visible dates | website build |
| [content_freshness_and_refresh_cadence](discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md) | Refresh on a schedule by re-measuring figures, not re-dating them; the build flags stale figures | website build, after launch |
| [measuring_ai_search_citations](discoverability_seo_and_aeo/measuring_ai_search_citations.md) | Referral analytics and a prompt log from day one; a fixed prompt set, each prompt run several times, share of answer, crawler check | website build, after launch |
| [report_each_ai_console_by_what_it_counts](discoverability_seo_and_aeo/report_each_ai_console_by_what_it_counts.md) | Google counts link impressions, ChatGPT website references, Bing citations; report each alone; paid apart from organic | at launch, after launch |
| [when_an_ai_gets_us_wrong](discoverability_seo_and_aeo/when_an_ai_gets_us_wrong.md) | Save the answer, settle the fact, fix our own pages, ask publishers; one fact sheet for everything | after launch |
| [ai_search_roi_from_citations_to_revenue](discoverability_seo_and_aeo/ai_search_roi_from_citations_to_revenue.md) | Three layers (citations → branded search → revenue); AI referral channel, branded view and enquiry log from day one; ROI only with a counterfactual | website build, after launch |
| [release_gate_for_pages_made_at_scale](discoverability_seo_and_aeo/release_gate_for_pages_made_at_scale.md) | Before generating any family of pages: a task, evidence and an on-page answer per URL; sibling-swap test; withhold when data is missing. Role pages possible, question pages on hold, company and city pages dropped | website build |
| [deep_pages_get_cited_not_the_homepage](discoverability_seo_and_aeo/deep_pages_get_cited_not_the_homepage.md) | Launch with one deep page per real question, not only a landing page; adding a page must be cheap | website build |
| [be_described_on_the_sites_ai_engines_read](discoverability_seo_and_aeo/be_described_on_the_sites_ai_engines_read.md) | Engines trust what others say about us: reviews, comparisons, Reddit, YouTube, press; being cited is not being recommended | at launch, after launch |
| [use_indian_placement_context_not_an_india_suffix](discoverability_seo_and_aeo/use_indian_placement_context_not_an_india_suffix.md) | Placement-drive vocabulary and specific situations pull us into Indian answers; a bare "India" doesn't | website build |
| [one_citable_asset_per_quarter](discoverability_seo_and_aeo/one_citable_asset_per_quarter.md) | A specific, dated, quotable checklist, pattern report or benchmark each quarter, on data that is ours to publish | after launch |

### landing_and_marketing_pages/

| Note | In one line | Matters at |
|---|---|---|
| [honest_comparison_that_says_where_we_dont_fit](landing_and_marketing_pages/honest_comparison_that_says_where_we_dont_fit.md) | A comparison table with a "what it skips" column, WePrepare as one row, a "not for" section, and questions that pick for the reader | website build |
| [comparison_claims_need_dated_evidence_and_an_owner](landing_and_marketing_pages/comparison_claims_need_dated_evidence_and_an_owner.md) | A dated source and an owner behind every cell; our published table names no product and misses the rivals colleges compare us with | website build |
| [forms_must_not_reject_real_people](landing_and_marketing_pages/forms_must_not_reject_real_people.md) | Accept real names, emails and phones; our sign-in says "College email" although any address works | website build |
| [turn_a_demo_or_webinar_into_question_led_chapters](landing_and_marketing_pages/turn_a_demo_or_webinar_into_question_led_chapters.md) | A demo page in question-led chapters with written answers; our demo speaks only to students, so placement officers need written sections | website build |
| [pages_made_to_be_forwarded_and_asked_how_they_heard](landing_and_marketing_pages/pages_made_to_be_forwarded_and_asked_how_they_heard.md) | Link previews and a one-page brief a placement officer can forward on WhatsApp; the form asks how they heard | website build |
| [one_canonical_description_everywhere](discoverability_seo_and_aeo/one_canonical_description_everywhere.md) | One description of WePrepare, word for word on every public surface | website build |
