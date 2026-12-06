# Measuring AI search citations: prompts, referrals, decay

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** after launch · **Sources:** [S001](../../SOURCES.md#s001), [S002](../../SOURCES.md#s002), [S003](../../SOURCES.md#s003) · **Updated:** 2026-12-06

## What to learn

There is no Search Console for Perplexity, so measure in four layers. (S001, S003)

1. **Ask the engines.** Run a fixed set of the questions buyers ask in ChatGPT with search, Perplexity and Google AI Overviews.
   - **The sources differ on scale.** S001 runs 10 prompts monthly; S003 runs 20–50 priority prompts weekly. Start with what we can sustain, and keep the prompts the same every time.
   - Log which sites are cited and where we appear in the list.
   - Log whether we are cited inline or only as a footnote.
   - **Run each prompt several times.** AI answers change every couple of days, so one run is a sample, not a result. (S002)
   - **Count share of answer.** When competitors are cited and we are not, log them too. Our share of the mentions against the competitive set is the real measure. (S003)
2. **Track referrals.**
   - Perplexity sends visits you can see in analytics; ChatGPT mostly does not.
   - Visits from a link copied out of an AI answer show up as Direct, not as a referral. (S003)
   - Watch growth in searches for our name: people who see a brand cited by an AI often search for it later.
   - For Google, watch AI Overview impressions in Search Console.
3. **Watch for decay.** A drop a couple of months after launch usually means the pages have gone stale. See [content_freshness_and_refresh_cadence.md](content_freshness_and_refresh_cadence.md).
4. **Check that the crawlers came.** If an engine's crawler never fetched a page, the engine cannot cite it. See [access_logs_that_show_ai_crawlers](../../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md). (S003)

Report each engine as its own line, never one blended score (see [how_perplexity_and_chatgpt_choose_what_to_cite.md](how_perplexity_and_chatgpt_choose_what_to_cite.md)).

**Don't judge by referrals alone.** Much of the value is never attributed: people see us named, then come later by searching our name. Judged on sessions alone, a good answer page looks like a failure. (S003)

**Don't trust opaque "AI visibility" scores.** Most are vendor composites. Track prompt-level citations we can check ourselves. (S003)

## How it applies to WePrepare

- The prompt set should be the questions our buyers (placement officers, placement cells) and users (students) actually ask an AI assistant. Draft ideas, to finalize at launch:
  - "AI mock interview platform for campus placements"
  - "How can a college prepare hundreds of students for placement interviews?"
  - "Practice a technical interview with AI"
- We have not chosen analytics for the public site. S001 assumes GA4. Choose it with student-data rules in mind: analytics on the public pages are not the same decision as tracking inside the app.

## Build in from day one

- [ ] **Public-page analytics that record the referring site of each visit,** so perplexity.ai, ChatGPT and Google each show up as their own line. Choose the tool with student-data rules in mind.
- [ ] **A prompt log ready to fill.** Columns: date, engine, prompt, run number, sites cited, competitors cited, our position, inline or footnote.

## At launch

- [ ] Take a baseline: the fixed prompt set in all three engines, each prompt run several times, logged.

## Keep doing after launch

- [ ] Every month, repeat the same prompts, each run several times, and log one line per engine.
- [ ] Watch referrals and searches for our name.

## Open questions

- Which analytics tool, and what may it collect? Decide together with the privacy policy (business_and_legal/).
