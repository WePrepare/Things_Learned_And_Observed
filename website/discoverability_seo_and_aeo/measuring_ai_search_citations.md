# Measuring AI search citations: prompts, referrals, decay

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** after launch · **Sources:** [S001](../../SOURCES.md#s001), [S002](../../SOURCES.md#s002), [S003](../../SOURCES.md#s003), [S004](../../SOURCES.md#s004), [S006](../../SOURCES.md#s006), [S007](../../SOURCES.md#s007), [S008](../../SOURCES.md#s008), [S011](../../SOURCES.md#s011), [S013](../../SOURCES.md#s013), [S016](../../SOURCES.md#s016), [S033](../../SOURCES.md#s033), [S036](../../SOURCES.md#s036) · **Updated:** 2026-12-07

## What to learn

Google, Bing and ChatGPT now publish their own AI numbers, each counting something different (see [report_each_ai_console_by_what_it_counts](report_each_ai_console_by_what_it_counts.md)). They don't show answers that only name us, or other engines such as Perplexity. For those, measure in five layers. (S001, S003, S004, S036)

1. **Ask the engines.** Run a fixed set of the questions buyers ask in ChatGPT with search, Perplexity and Google AI Overviews.
   - **The sources differ on scale.** S001 runs 10 prompts monthly; S003 runs 20–50 priority prompts weekly; S006 says both in different places; S007 runs 20–30 monthly; S011 runs 15–25 monthly, each 3–5 times; S013 says five prompts are enough to start. Start with what we can sustain.
   - **Make it its own funnel stage,** reviewed in the same monthly meeting as pipeline. (S013; see [go_to_market_is_six_decisions_not_a_launch_deck](../../product_and_growth/go_to_market_and_distribution/go_to_market_is_six_decisions_not_a_launch_deck.md))
   - **Log mentions, citations and recommendations separately.** Most AI visibility is a mention without a link, which analytics never see. For a recommendation, record the qualifier the engine used ("best for…"): it shows what the engine thinks we are for. (S011)
   - **Tools exist to automate this** (S011 names Peec.ai, Otterly AI and Nightwatch). The manual baseline is free and takes an afternoon. (S011)
   - **Freeze the prompt panel, at least for a quarter.** A panel that changes makes every trend meaningless. (S007)
   - **Mix three shapes of prompt:** definitional ("what is…"), comparison ("X vs Y") and buying intent ("which should we use for…"). Engines cite different sources for each. Take them from sales calls, support questions and Search Console queries, phrased as buyers phrase them. (S007)
   - **Judge the trend over two to three months, never a single run.** Answers vary from run to run. (S007)
   - **Share of voice** is our citations divided by all citations in the same prompts. It matters once we appear at all. (S007)
   - **Log how accurately the answer describes us,** not only whether it names us. (S006)
   - **For Google queries, log whether an AI Overview appeared at all,** and which of our URLs it cited, if any. (S016)
   - **Log the tone too:** positive, neutral or negative. Track visibility, share of voice and sentiment per engine. (S008)
   - **Log whether it was paid or organic,** with the label exactly as shown, plus the place, language, device and whether the person was signed in. Keep the runs where we didn't appear. (S033)
   - Log which sites are cited and where we appear in the list.
   - Log whether we are cited inline or only as a footnote.
   - **Run each prompt several times.** AI answers change every couple of days, so one run is a sample, not a result. (S002)
   - **Count share of answer.** When competitors are cited and we are not, log them too. Our share of the mentions against the competitive set is the real measure. (S003)
2. **Track referrals.**
   - Perplexity sends visits you can see in analytics; ChatGPT mostly does not.
   - Visits from a link copied out of an AI answer show up as Direct, not as a referral. (S003)
   - **Ask people how they heard about us,** on the enquiry form and on calls. AI assistants show up in those answers months before they show up in dashboards. (S006; see [pages_made_to_be_forwarded_and_asked_how_they_heard](../landing_and_marketing_pages/pages_made_to_be_forwarded_and_asked_how_they_heard.md))
   - **Expect the effect on pipeline a quarter later.** Cited buyers arrive later, through searches for our name, direct visits and WhatsApp. Track citation share weekly and revenue quarterly. (S006)
   - Watch growth in searches for our name: people who see a brand cited by an AI often search for it later.
   - For Google, watch AI Overview impressions in Search Console.
3. **Watch for decay.** A drop a couple of months after launch usually means the pages have gone stale. See [content_freshness_and_refresh_cadence.md](content_freshness_and_refresh_cadence.md).
4. **Check that the crawlers came.** If an engine's crawler never fetched a page, the engine cannot cite it. See [access_logs_that_show_ai_crawlers](../../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md). (S003)
5. **Check the category, not only the citation.** (S004)
   - Read each answer for what market the engine thinks the question is about, and where it puts us.
   - A well-cited answer can still put us in the wrong market. A citation shows where a claim came from; it does not show the claim is true, or that the source is independent.
   - Check across several engines, not one. S004 used six: ChatGPT Search, Claude, Google AI, Copilot, Perplexity, Grok.
   - See [make_our_category_unmistakable_to_every_engine](make_our_category_unmistakable_to_every_engine.md).
   - S004 ran each prompt once and calls its result "a snapshot". For tracking, S002's advice still holds: run each prompt several times.

Report each engine as its own line, never one blended score (see [how_perplexity_and_chatgpt_choose_what_to_cite.md](how_perplexity_and_chatgpt_choose_what_to_cite.md)).

**This note is Layer 1 of a three-layer chain.** Citations lead, branded search follows, and revenue comes last. See [ai_search_roi_from_citations_to_revenue](ai_search_roi_from_citations_to_revenue.md). (S007)

**Don't judge by referrals alone.** Much of the value is never attributed: people see us named, then come later by searching our name. Judged on sessions alone, a good answer page looks like a failure. (S003)

**Don't trust opaque "AI visibility" scores.** Most are vendor composites. Track prompt-level citations we can check ourselves. (S003) A score from one platform ("we rank in ChatGPT") measures the wrong layer if engines disagree on what we are. (S004)

## How it applies to WePrepare

- The prompt set should be the questions our buyers (placement officers, placement cells) and users (students) actually ask an AI assistant. Draft ideas, to finalize at launch:
  - "AI mock interview platform for campus placements"
  - "How can a college prepare hundreds of students for placement interviews?"
  - "Practice a technical interview with AI"
- We have not chosen analytics for the public site. S001 assumes GA4. Choose it with student-data rules in mind: analytics on the public pages are not the same decision as tracking inside the app.

## Build in from day one

- [ ] **Public-page analytics that record the referring site of each visit,** so perplexity.ai, ChatGPT and Google each show up as their own line. Choose the tool with student-data rules in mind.
- [ ] **A prompt log ready to fill.** Columns: date, engine, prompt, run number, category the engine assumed, description accurate (and what was wrong), tone, visibility type (mention, citation or recommendation, with the qualifier), Overview shown (Google only), our URL cited, paid or organic (label as shown), place, language and sign-in state, sites cited, competitors cited, our position, inline or footnote.

## At launch

- [ ] Take a baseline: the fixed prompt set in all three engines, each prompt run several times, logged.

## Keep doing after launch

- [ ] Every month, repeat the same prompts, each run several times, and log one line per engine.
- [ ] Watch referrals and searches for our name.

## Open questions

- Which analytics tool, and what may it collect? Decide together with the privacy policy (business_and_legal/).
