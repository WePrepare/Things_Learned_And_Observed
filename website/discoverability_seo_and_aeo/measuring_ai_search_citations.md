# Measuring AI search citations: prompts, referrals, decay

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** after launch · **Sources:** [S001](../../SOURCES.md#s001) · **Updated:** 2026-12-06

## What the sources say

**S001:** "There is no Search Console for Perplexity." The article measures in three layers:

1. **Ask the engines.** Every month, run 10 buying prompts in 3 engines: ChatGPT (with search), Perplexity and Google AI Overviews.
   - Log which domain is cited, its position in the inline list, and whether it is cited inline or as a footnote.
   - Perplexity is the easiest to audit because its citations are inline.
2. **Track referrals.**
   - Perplexity sends measurable referral traffic from perplexity.ai; ChatGPT "largely does not".
   - In GA4, segment those referrals and watch growth in branded search: people who see a brand cited by an AI often search for it later.
   - For Google AI Overviews, watch AI Overview impressions in Google Search Console.
3. **Watch decay.** A drop in citation share about 2 months after shipping almost always means freshness. See [content_freshness_and_refresh_cadence.md](content_freshness_and_refresh_cadence.md).

Report each engine as its own line. One blended AI-visibility score hides the split (see [how_perplexity_and_chatgpt_choose_what_to_cite.md](how_perplexity_and_chatgpt_choose_what_to_cite.md)).

## What it means for WePrepare

- The prompt set should be the questions our buyers (placement officers, placement cells) and users (students) actually ask an AI assistant. Draft ideas, to finalize at launch:
  - "AI mock interview platform for campus placements"
  - "How can a college prepare hundreds of students for placement interviews?"
  - "Practice a technical interview with AI"
- We have not chosen analytics for the public site. S001 assumes GA4. Choose it with student-data rules in mind: analytics on the public pages are not the same decision as tracking inside the app.

## Do this

- [ ] At launch, take a baseline: 10 prompts × 3 engines, logged.
- [ ] Every month after that, repeat the same prompts and log one line per engine.
- [ ] Track perplexity.ai referrals and branded search in whatever analytics we pick.

## Open questions

- Which analytics tool, and what may it collect? Decide together with the privacy policy (business_and_legal/).
