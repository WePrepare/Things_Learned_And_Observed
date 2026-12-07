# Report each AI-visibility number by what it counts, and never add them up

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** at launch, after launch · **Sources:** [S033](../../SOURCES.md#s033), [S035](../../SOURCES.md#s035), [S036](../../SOURCES.md#s036) · **Updated:** 2026-12-07

Earlier sources (S001–S016) were written before these reports existed and rely on asking the engines by hand. That is still needed for what the reports leave out. The hand method is in [measuring_ai_search_citations](measuring_ai_search_citations.md).

## What to learn

- **Three companies now give site owners AI numbers, and each counts a different event.** (S036)

  | Console | Call it | What it counts | What it misses |
  |---|---|---|---|
  | Google Search Console | Google AI link impressions and clicks | A person was shown, or clicked, our link in AI Overviews or AI Mode | The question asked; the two features separately; the Gemini app |
  | ChatGPT Business Hub | ChatGPT website references | ChatGPT referenced our **website** | Answers that only name us; the prompts |
  | Bing Webmaster Tools | Bing AI citations | Our page shown as a source in Copilot or Bing | Clicks; the questions asked |

- **Never add them together,** and keep any ratio inside one console and one time window. (S036)
- **ChatGPT's "mention" isn't what most tools call a mention.** An answer can recommend us by name while citing other sites, and count as nothing. (S036)
- **Google's AI clicks are a slice of our Google clicks, not extra traffic.** They were already in the total. (S035)
- **They count people, not AI crawlers.** Crawlers show up only in our server logs (see [access_logs_that_show_ai_crawlers](../../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md)). (S035)
- **A blank is unknown, not zero.** Small sites may see nothing at first. (S035, S036)
- **Impression share comes as a band,** such as 40–60%. Quote the band; don't average it. (S035)
- **Compare click rates like for like:** same pages, dates and kind of query, with enough impressions to mean something. (S035)
- **Keep paid and organic apart.** An ad shown beside an AI answer is labelled "Sponsored". It isn't a citation, and it isn't a recommendation. (S033)
- **A screenshot proves one answer, once.** Record the exact query, the time, the place, the language, whether the person was signed in, the label and the link. (S033)
- **Before trusting an outside score, ask four things:** which questions, which engines, how many runs, and divided by what. (S036)

## How it applies to WePrepare

- **All three need a website,** so none of this starts before launch. It costs nothing to set up then.
- **Expect blanks for months.** A new site has few impressions. Don't read that as failure.
- **The question list still comes from us:** from placement officers, students and the colleges that say no. No console shows what people asked.
- **We run no ads,** so any "Sponsored" result with our name would be a surprise worth checking.

**The monthly report, in five lines** (from S035):
1. Google Search total.
2. Of which, AI features, shown as a share of line 1.
3. Pages that earn AI clicks steadily.
4. Topics, with the band, if Google shows them.
5. Enquiries and sign-ups, from our own records.

Then, each on its own line: ChatGPT website references, and Bing AI citations.

## At launch

- [ ] Set up Search Console and Bing Webmaster Tools. Claim the business in ChatGPT, if we are eligible.
- [ ] Write each metric's definition into the report, with the date we read it.

## Keep doing after launch

- [ ] Monthly: the five-line report, plus one line each for ChatGPT and Bing. Never a combined total.

## Open questions

- Is an Indian online service eligible to claim a profile in ChatGPT? S036 says eligibility widened on 19 November 2026; check at launch.
