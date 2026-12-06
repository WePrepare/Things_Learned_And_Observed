# Website launch checklist

What the website must have from its first version, so none of it has to be added later. Then what to do on launch day, and what to keep doing. Each item links to the note that explains why. Tick an item only when it is true on the live site.

## Build in from day one

**Message (decided before any copy is written)**
- [ ] The positioning sentence ("We are the ___ for ___ who struggle with ___, unlike ___") is written and agreed. It lives in one config place with the canonical description. → [positioning_is_a_decision_not_a_tagline](../product_and_growth/positioning_and_messaging/positioning_is_a_decision_not_a_tagline.md)
- [ ] The homepage follows the hierarchy: a hero (who + outcome, no feature list), three pillars, then links to the proof pages. → [messaging_hierarchy_one_liner_pillars_proof](../product_and_growth/positioning_and_messaging/messaging_hierarchy_one_liner_pillars_proof.md)
- [ ] A pillar cannot ship without proof: the build refuses a pillar whose quote or figure is empty. No placement-outcome promises until pilots prove them. → [messaging_hierarchy_one_liner_pillars_proof](../product_and_growth/positioning_and_messaging/messaging_hierarchy_one_liner_pillars_proof.md)
- [ ] The homepage states the old way in one line, then why it breaks now, our new way, and the proof. → [competitive_framing_name_the_old_way](../product_and_growth/positioning_and_messaging/competitive_framing_name_the_old_way.md)
- [ ] Every page opens with a buyer situation in the buyer's own words (from interview notes), then mechanism, evidence and limit; the five questions are a review step before any page, post or deck goes out. → [lead_with_the_buyers_situation_then_the_mechanism](../product_and_growth/positioning_and_messaging/lead_with_the_buyers_situation_then_the_mechanism.md)
- [ ] Every claim is labelled capability, outcome or estimate and links to evidence of that kind; outcome claims wait for pilot evidence. → [lead_with_the_buyers_situation_then_the_mechanism](../product_and_growth/positioning_and_messaging/lead_with_the_buyers_situation_then_the_mechanism.md)
- [ ] A plain facts section for comparing buyers: setup, rounds covered, where data is stored and which providers process it. → [lead_with_the_buyers_situation_then_the_mechanism](../product_and_growth/positioning_and_messaging/lead_with_the_buyers_situation_then_the_mechanism.md)
- [ ] The hero one-liner can be swapped in one place, and business enquiries and demo requests are counted as conversions. → [positioning_sprint_from_interviews_to_a_tested_one_liner](../product_and_growth/positioning_and_messaging/positioning_sprint_from_interviews_to_a_tested_one_liner.md)

**Rendering and crawling**
- [ ] Public pages are static HTML. No text or number appears only after JavaScript runs. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] A build check fetches every public page without JavaScript and fails if the answer text is missing. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The build generates `robots.txt` and `sitemap.xml` from the list of public pages. App routes stay out of the index; AI search crawlers are allowed on public pages. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The build checks every public page: one H1 and ordered headings, title and meta description within length, a self-referencing canonical, in the sitemap, no orphan pages, within three clicks of home. → [technical_seo_basics_the_build_checks](../website/discoverability_seo_and_aeo/technical_seo_basics_the_build_checks.md)
- [ ] A Core Web Vitals budget for public pages (LCP < 2.5 s, INP < 200 ms, CLS < 0.1), measured on every build. → [technical_seo_basics_the_build_checks](../website/discoverability_seo_and_aeo/technical_seo_basics_the_build_checks.md)
- [ ] One version of each page, written for people; no AI-only variants. → [technical_seo_basics_the_build_checks](../website/discoverability_seo_and_aeo/technical_seo_basics_the_build_checks.md)
- [ ] Before any family of pages is generated: a URL map (reader task, nearest sibling, useful difference, dated inputs, owner, decision), templates tested on a well-supported, a sparse and an awkward case, and review covering the sibling-swap test and metadata. → [release_gate_for_pages_made_at_scale](../website/discoverability_seo_and_aeo/release_gate_for_pages_made_at_scale.md)
- [ ] Templates withhold a page when an essential field is empty; the build enforces it. → [release_gate_for_pages_made_at_scale](../website/discoverability_seo_and_aeo/release_gate_for_pages_made_at_scale.md)
- [ ] The build generates `/llms.txt` from the canonical description and the page list. No `/pricing.md` while the no-prices rule stands. → [llms_txt_and_machine_readable_files](../website/discoverability_seo_and_aeo/llms_txt_and_machine_readable_files.md)
- [ ] robots.txt allows OAI-SearchBot and the other companies' search crawlers (from their current published lists). The decision on training crawlers (GPTBot and others) is written down with its reason. → [allow_ai_search_crawlers_decide_training_separately](../website/discoverability_seo_and_aeo/allow_ai_search_crawlers_decide_training_separately.md)

**Category**
- [ ] Every page's opening names our category in a buyer's words ("interview practice for students preparing for campus placements"). → [make_our_category_unmistakable_to_every_engine](../website/discoverability_seo_and_aeo/make_our_category_unmistakable_to_every_engine.md)
- [ ] The homepage and About page say plainly what WePrepare is not (not an employer screening tool, not an exam-prep test series). → [make_our_category_unmistakable_to_every_engine](../website/discoverability_seo_and_aeo/make_our_category_unmistakable_to_every_engine.md)
- [ ] One category leads; every feature page presents its feature as part of interview practice. → [make_our_category_unmistakable_to_every_engine](../website/discoverability_seo_and_aeo/make_our_category_unmistakable_to_every_engine.md)
- [ ] Pages use the placement vocabulary placement officers and students actually use (confirmed with them), and deep pages answer specific situations (type of college, batch size, kind of drive). → [use_indian_placement_context_not_an_india_suffix](../website/discoverability_seo_and_aeo/use_indian_placement_context_not_an_india_suffix.md)

**Site shape**
- [ ] The site launches with deep pages, one per real question, not only a landing page. → [deep_pages_get_cited_not_the_homepage](../website/discoverability_seo_and_aeo/deep_pages_get_cited_not_the_homepage.md)
- [ ] Deep pages are planned as clusters: a hub per buyer question, with spokes for comparisons, alternatives, best fit, measuring results, rollout, and the cost question without a price. → [deep_pages_get_cited_not_the_homepage](../website/discoverability_seo_and_aeo/deep_pages_get_cited_not_the_homepage.md)
- [ ] One content file per page; sitemap, schema and links are generated from it, so adding a page is cheap. → [deep_pages_get_cited_not_the_homepage](../website/discoverability_seo_and_aeo/deep_pages_get_cited_not_the_homepage.md)

**Page structure**
- [ ] A section template: question heading → a short answer that stands on its own (required field) → detail. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] A comparison component that renders a real HTML `<table>`; processes are numbered lists. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] Every answer, figure and claim is in text, never only inside an image. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] Question headings, follow-ups included. The cost question is answered without a price (no-prices rule). → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)

**Marketing pages**
- [ ] A comparison page: options as rows (WePrepare included); columns for best for, what it does, what it skips. No prices. → [honest_comparison_that_says_where_we_dont_fit](../website/landing_and_marketing_pages/honest_comparison_that_says_where_we_dont_fit.md)
- [ ] A plain "who WePrepare is not for" section. → [honest_comparison_that_says_where_we_dont_fit](../website/landing_and_marketing_pages/honest_comparison_that_says_where_we_dont_fit.md)
- [ ] A short ordered set of questions that helps a placement officer choose, ending at another option where that is the honest answer. → [honest_comparison_that_says_where_we_dont_fit](../website/landing_and_marketing_pages/honest_comparison_that_says_where_we_dont_fit.md)
- [ ] Every public page has link-preview tags (Open Graph title, description, image) generated from its content and the canonical description. → [pages_made_to_be_forwarded_and_asked_how_they_heard](../website/landing_and_marketing_pages/pages_made_to_be_forwarded_and_asked_how_they_heard.md)
- [ ] Generated faces and voices (our interviewers, the demo candidate) are labelled as AI in demos, videos and screenshots used outward. → [agent_guardrails_from_day_one](../ai_and_llm/safety_and_guardrails/agent_guardrails_from_day_one.md)
- [ ] The demo page is built as question-led chapters, each with a written answer, the clip, evidence, limits and a next step; a way to reach a person is on the page. → [turn_a_demo_or_webinar_into_question_led_chapters](../website/landing_and_marketing_pages/turn_a_demo_or_webinar_into_question_led_chapters.md)
- [ ] Written sections answer what the video doesn't: what a college needs, what a placement officer can see, what WePrepare doesn't do. → [turn_a_demo_or_webinar_into_question_led_chapters](../website/landing_and_marketing_pages/turn_a_demo_or_webinar_into_question_led_chapters.md)
- [ ] Captions, transcript and chapter times are generated from the narration timings, plus a transcript of the speech in the footage. → [turn_a_demo_or_webinar_into_question_led_chapters](../website/landing_and_marketing_pages/turn_a_demo_or_webinar_into_question_led_chapters.md)
- [ ] A one-page brief for management, as a web page and a PDF from one source, that a placement officer can forward. → [pages_made_to_be_forwarded_and_asked_how_they_heard](../website/landing_and_marketing_pages/pages_made_to_be_forwarded_and_asked_how_they_heard.md)
- [ ] The enquiry form asks "How did you first hear about us?" as a dropdown (shuffled order) plus free text, with an explicit AI-assistant option (AI assistant, search, another college, WhatsApp, other), saved to the enquiry log. → [pages_made_to_be_forwarded_and_asked_how_they_heard](../website/landing_and_marketing_pages/pages_made_to_be_forwarded_and_asked_how_they_heard.md)

**Figures and dates**
- [ ] One figures file: every figure has a value, a source link and a date. Pages read from it and show the source and date. The build fails on a figure without a source or date. → [page_structure_that_ai_engines_quote](../website/discoverability_seo_and_aeo/page_structure_that_ai_engines_quote.md)
- [ ] The build warns when a figure is older than the refresh period. → [content_freshness_and_refresh_cadence](../website/discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md)
- [ ] Published and last-updated dates appear on every content page, filled in automatically; `dateModified` updates when the content changes. → [structured_data_faqpage_and_article_schema](../website/discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md)

**Generated metadata**
- [ ] The build generates Article + FAQPage JSON-LD from the page's own content, with the same dates as the page. → [structured_data_faqpage_and_article_schema](../website/discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md)
- [ ] The canonical description lives in one config value. The meta description, link-preview tags, Organization schema, footer and About section all read it from there. It replaces today's four versions (org line, "AI Interviewer" title, shell meta description, demo video opening line). → [one_canonical_description_everywhere](../website/discoverability_seo_and_aeo/one_canonical_description_everywhere.md)
- [ ] Organization schema lists our official profiles via `sameAs` (GitHub org, LinkedIn, …), generated from the same config. → [structured_data_faqpage_and_article_schema](../website/discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md)
- [ ] Every content page has an author block (name, title, short bio, from one config entry per co-founder) that also produces the Person schema. → [show_first_hand_experience_and_named_expertise](../website/discoverability_seo_and_aeo/show_first_hand_experience_and_named_expertise.md)
- [ ] A public "How we measure" page; every figure on the site links to its method. → [show_first_hand_experience_and_named_expertise](../website/discoverability_seo_and_aeo/show_first_hand_experience_and_named_expertise.md)
- [ ] Screenshots are real captures, captioned "sample student" where demo data appears; nothing on the public site sits behind a form or sign-in. → [show_first_hand_experience_and_named_expertise](../website/discoverability_seo_and_aeo/show_first_hand_experience_and_named_expertise.md)
- [ ] BreadcrumbList schema is generated from the site structure; the build validates every page's JSON-LD (parses, known types, matches the visible content); spot-checked in the Rich Results Test before launch. → [structured_data_faqpage_and_article_schema](../website/discoverability_seo_and_aeo/structured_data_faqpage_and_article_schema.md)

**Measurement**
- [ ] Public-page analytics record the referring site of each visit (chosen with student-data rules in mind). → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] A prompt log is ready to fill: date, engine, prompt, run number, category the engine assumed, description accurate (and what was wrong), tone, visibility type (mention, citation or recommendation, with the qualifier), Overview shown (Google only), our URL cited, sites cited, competitors cited, our position, inline or footnote. The prompt panel mixes definitional, comparison and buying-intent prompts, and is frozen for at least a quarter. → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] The analytics has an AI-assistant channel (chatgpt.com, perplexity.ai, claude.ai, gemini.google.com, copilot.microsoft.com), reported per platform. → [ai_search_roi_from_citations_to_revenue](../website/discoverability_seo_and_aeo/ai_search_roi_from_citations_to_revenue.md)
- [ ] A saved branded-query view in Search Console: the one-word name and close variants (the name is also an ordinary phrase), and the founders' names with our category. → [ai_search_roi_from_citations_to_revenue](../website/discoverability_seo_and_aeo/ai_search_roi_from_citations_to_revenue.md)
- [ ] The enquiry form saves how the visitor arrived (landing page, referring site, campaign tags, ad click ID if present), and the privacy notice says so. → [paid_search_optimise_for_qualified_enquiries](../product_and_growth/go_to_market_and_distribution/paid_search_optimise_for_qualified_enquiries.md)
- [ ] An enquiry log records each enquiry's first-contact date, the date each later stage was reached, self-reported source, outcome (went ahead, chose another option, no decision, deferred until a date), our guess at the reason, the buyer's own words, and our interpretation. → [ai_search_roi_from_citations_to_revenue](../website/discoverability_seo_and_aeo/ai_search_roi_from_citations_to_revenue.md) → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)

## At launch

- [ ] The site is registered in Bing Webmaster Tools and Google Search Console, with the sitemap submitted. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The website URL is set on the WePrepare GitHub org. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The canonical description is used on the GitHub org, LinkedIn, Crunchbase, directory listings and the pitch deck. The entity audit is done: the brand, the founders and the product names were searched on each platform and made identical. → [one_canonical_description_everywhere](../website/discoverability_seo_and_aeo/one_canonical_description_everywhere.md)
- [ ] Baseline logged: the fixed prompt set in all three engines, each prompt run several times.
- [ ] Baselines recorded for the other two layers: branded impressions, and AI referral volume per platform. → [ai_search_roi_from_citations_to_revenue](../website/discoverability_seo_and_aeo/ai_search_roi_from_citations_to_revenue.md)
- [ ] Category audit: a buyer question that doesn't name us, plus "what is WePrepare?", asked in six engines (ChatGPT Search, Claude, Google AI, Copilot, Perplexity, Grok). The category each engine assumes is recorded. → [make_our_category_unmistakable_to_every_engine](../website/discoverability_seo_and_aeo/make_our_category_unmistakable_to_every_engine.md) → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] Demo videos published on YouTube carry an accurate full transcript, chapters, a description opening with the canonical description, and an AI label on generated faces and voices. → [be_described_on_the_sites_ai_engines_read](../website/discoverability_seo_and_aeo/be_described_on_the_sites_ai_engines_read.md)
- [ ] The first citable asset is picked, with an owner, on data that is ours to publish. → [one_citable_asset_per_quarter](../website/discoverability_seo_and_aeo/one_citable_asset_per_quarter.md)
- [ ] The refresh has an owner, a schedule and a written runbook. → [content_freshness_and_refresh_cadence](../website/discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md)

## Keep doing after launch

- [ ] When an input behind a family of pages changes (a role definition, a round's format), its owner updates or withdraws the affected pages. → [release_gate_for_pages_made_at_scale](../website/discoverability_seo_and_aeo/release_gate_for_pages_made_at_scale.md)
- [ ] When a screen or feature shown in the demo changes: its chapter rechecked, and the text or clip updated. → [turn_a_demo_or_webinar_into_question_led_chapters](../website/landing_and_marketing_pages/turn_a_demo_or_webinar_into_question_led_chapters.md)
- [ ] Monthly: the branded view recorded (impressions, clicks, position, number of different branded queries) next to the citation log; judged on the two-to-three-month trend. → [ai_search_roi_from_citations_to_revenue](../website/discoverability_seo_and_aeo/ai_search_roi_from_citations_to_revenue.md)

- [ ] Quarterly: one specific, dated, quotable asset published. → [one_citable_asset_per_quarter](../website/discoverability_seo_and_aeo/one_citable_asset_per_quarter.md)
- [ ] On every discovery call: ask "How did you first hear about us?" and log it next to the form answers. → [pages_made_to_be_forwarded_and_asked_how_they_heard](../website/landing_and_marketing_pages/pages_made_to_be_forwarded_and_asked_how_they_heard.md)

- [ ] Monthly: the same prompts in each engine, each run several times, one line per engine; referrals and searches for our name watched. → [measuring_ai_search_citations](../website/discoverability_seo_and_aeo/measuring_ai_search_citations.md)
- [ ] On each refresh: the category audit repeated; a wrong category is fixed in our description everywhere, not only on our pages. → [make_our_category_unmistakable_to_every_engine](../website/discoverability_seo_and_aeo/make_our_category_unmistakable_to_every_engine.md)
- [ ] On each refresh: every figure re-measured, tables updated, one new external source added. → [content_freshness_and_refresh_cadence](../website/discoverability_seo_and_aeo/content_freshness_and_refresh_cadence.md)
- [ ] After each new or changed page: the crawler report shows the AI crawlers fetched it and got a 200. → [access_logs_that_show_ai_crawlers](../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md)
