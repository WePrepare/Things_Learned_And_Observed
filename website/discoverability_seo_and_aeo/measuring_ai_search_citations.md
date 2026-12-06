# Measuring AI search citations: prompts, referrals, decay

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** after launch · **Sources:** [S001](../../SOURCES.md#s001), [S002](../../SOURCES.md#s002) · **Updated:** 2026-12-06

## What to learn

There is no Search Console for Perplexity, so measure in three layers. (S001)

1. **Ask the engines.** Every month, run a fixed set of the questions buyers ask (S001 uses 10) in ChatGPT with search, Perplexity and Google AI Overviews.
   - Log which sites are cited and where we appear in the list.
   - Log whether we are cited inline or only as a footnote.
   - **Run each prompt several times.** AI answers change every couple of days, so one run is a sample, not a result. (S002)
2. **Track referrals.**
   - Perplexity sends visits you can see in analytics; ChatGPT mostly does not.
   - Watch growth in searches for our name: people who see a brand cited by an AI often search for it later.
   - For Google, watch AI Overview impressions in Search Console.
3. **Watch for decay.** A drop a couple of months after launch usually means the pages have gone stale. See [content_freshness_and_refresh_cadence.md](content_freshness_and_refresh_cadence.md).

Report each engine as its own line, never one blended score (see [how_perplexity_and_chatgpt_choose_what_to_cite.md](how_perplexity_and_chatgpt_choose_what_to_cite.md)).

## How it applies to WePrepare

- The prompt set should be the questions our buyers (placement officers, placement cells) and users (students) actually ask an AI assistant. Draft ideas, to finalize at launch:
  - "AI mock interview platform for campus placements"
  - "How can a college prepare hundreds of students for placement interviews?"
  - "Practice a technical interview with AI"
- We have not chosen analytics for the public site. S001 assumes GA4. Choose it with student-data rules in mind: analytics on the public pages are not the same decision as tracking inside the app.

## Build in from day one

- [ ] **Public-page analytics that record the referring site of each visit,** so perplexity.ai, ChatGPT and Google each show up as their own line. Choose the tool with student-data rules in mind.
- [ ] **A prompt log ready to fill.** Columns: date, engine, prompt, run number, sites cited, our position, inline or footnote.

## At launch

- [ ] Take a baseline: the fixed prompt set in all three engines, each prompt run several times, logged.

## Keep doing after launch

- [ ] Every month, repeat the same prompts, each run several times, and log one line per engine.
- [ ] Watch referrals and searches for our name.

## Open questions

- Which analytics tool, and what may it collect? Decide together with the privacy policy (business_and_legal/).
