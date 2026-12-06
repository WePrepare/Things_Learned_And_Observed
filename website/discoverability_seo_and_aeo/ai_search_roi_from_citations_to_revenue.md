# AI search ROI: measure a chain from citations to revenue, not a click

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build, after launch · **Sources:** [S007](../../SOURCES.md#s007) · **Updated:** 2026-12-06

## What to learn

- **The click is the wrong unit.** Most AI-search influence never becomes a referral visit, and many of the visits that do arrive are filed as Direct. Last-click attribution "systematically defunds everything that creates demand while rewarding everything that harvests it." (S007)
- **Measure three layers, each with its own data and pace.** (S007)

  | Layer | Question | Main measure | Pace |
  |---|---|---|---|
  | 1. Citation presence | Are AI engines naming us? | Citation rate over a fixed prompt panel, per engine | Monthly, judged on a 2–3 month trend |
  | 2. Branded demand | Is that exposure reaching people? | Branded impressions and clicks in Search Console | Monthly, expecting a 2–3 month lag |
  | 3. Attributed revenue | Did it produce pipeline? | AI-assisted pipeline and closed revenue, at stated strictness levels | Quarterly, matched to the sales cycle |

- **Each layer checks the others.**
  - Citations rising for two quarters with no branded movement means the wrong audience or a forgettable name. That is a positioning problem, not a measurement problem.
  - Branded movement without citation data means we can't repeat the win. (S007)
- **Layer 2: the branded-search view.** (S007)
  - Save a Search Console view of queries containing the brand name and its misspellings.
  - Each month, record branded impressions, branded clicks, average position on the brand term, and the number of different branded queries.
  - New spellings, and "founder name + category" searches, mean strangers are meeting us somewhere upstream.
  - The signature of AI influence: branded impressions rise while unbranded search stays flat or falls.
  - Compare the timing against publish dates and press mentions, so the cause stays traceable.
- **Layer 3 uses three instruments, because each one is wrong in a different way.** (S007)
  1. **AI referrals, per platform.** Group visits from chatgpt.com, perplexity.ai, claude.ai, gemini.google.com and copilot.microsoft.com into their own analytics channel, and read each platform separately.
  2. **Ask buyers.** Use a "How did you hear about us?" field with an explicit AI-assistant option, and ask the same question on every sales call.
     - People pick the first dropdown option, give vague answers, and remember only the most memorable touch.
     - So pair the answers with tracked data; never use them alone.
  3. **Attribution windows longer than the sales cycle.**
     - Set the lookback near the slowest typical deal, not a default 30 days.
     - Report cohorts by the month of first contact.
     - A window shorter than the cycle "does not produce conservative numbers. It produces wrong numbers."
- **ROI is not attributed revenue.** (S007)
  - ROI = (incremental gross profit from AI search − program cost) ÷ program cost × 100.
  - Use gross profit, not revenue.
  - State the comparison used to estimate what would have happened anyway, the period, and which costs count.
  - Keep the evidence levels apart and count no deal twice: referrals and self-reports give attributed revenue; branded search gives a modelled scenario; zero-click exposure is visibility only.
  - If what is incremental can't be estimated credibly, report attributed pipeline and do not call it ROI.
- **Causality needs an experiment.** (S007)
  - Attribution shows which touches were present, not which ones caused the sale.
  - A geographic holdout pauses one channel in matched regions for a few weeks and compares total pipeline from the CRM.
  - At low volumes the result is directional only.
- **Mistakes that kill programs:** (S007)
  - counting only direct AI referrals;
  - judging single snapshots;
  - attribution windows shorter than the cycle;
  - a prompt panel that drifts;
  - buying a tracking tool before the panel, the branded view and the reporting levels are defined.
- **Keep last-click for what it measures:** the channel that closed the deal, not the one that created it. (S007)

## How it applies to WePrepare

- **Our name is an ordinary phrase.** "WePrepare" reads as "we prepare", so a loose brand filter will catch unrelated searches.
  - The branded view should match the one-word spelling and close variants ("weprepare", "we prepare interview", "weprepare placement").
  - It should also match the founders' names with our category.
  - Check whether other products or companies use the name.
- **Our sales cycle is unknown and probably long.** Colleges decide through management approval and around the academic and placement calendar. Until pilots show the real cycle, use a generous window and report by first-contact month.
- **We have no CRM or enquiry log yet.** Enquiries come through a mailto. Layer 3 needs, from the first enquiry: the date, the self-reported source, and what happened next.
- **Holdouts are far off.** They need volume we won't have for a long time. Keep this as reference, and don't claim ROI before then; report the three layers instead.

## Build in from day one

- [ ] **An AI-assistant channel in the analytics:** chatgpt.com, perplexity.ai, claude.ai, gemini.google.com and copilot.microsoft.com grouped together, reported per platform.
- [ ] **A saved branded-query view in Search Console** from launch: the brand's spellings, and the founders' names with our category.
- [ ] **An enquiry log** (even a simple one) that records first-contact date, the self-reported source and the outcome, so cohorts and Layer 3 are possible later. The outcome columns are set out in [ask_the_colleges_that_say_no](../../product_and_growth/user_research/ask_the_colleges_that_say_no.md).

## At launch

- [ ] Record baselines: citation rate per engine, branded impressions, AI referral volume.

## Keep doing after launch

- [ ] Monthly: record the branded view (impressions, clicks, position, number of different branded queries) next to the citation log.
- [ ] Quarterly: report the three layers separately. Call it ROI only when there is a credible comparison for what would have happened anyway.

## Open questions

- Which analytics tool? It must support custom channel grouping by referrer, and suit student-data rules (see [measuring_ai_search_citations](measuring_ai_search_citations.md)).
- Do other companies or products use the name WePrepare? Check before setting the branded filter.
