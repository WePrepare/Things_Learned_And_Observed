# A release gate for pages made at scale: a task, evidence and an answer for every URL

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S024](../../SOURCES.md#s024) · **Updated:** 2026-12-06

## What to learn

- **Google judges purpose and value, not who wrote the page.** Its "scaled content abuse" policy targets many pages made mainly to manipulate rankings, with little value, "regardless of how it is created". AI-written pages are not banned. A human editor alone doesn't make a batch useful. (S024)
- **There is no safe number of pages.** 500 is not proof of abuse, and 50 is not proof of quality. (S024)
- **Give every proposed URL one sentence:** "This page helps [reader] complete [task] in [context], using [evidence], so they can [make progress]." If the evidence doesn't exist, that's a research gap, not a reason to ask the model for more persuasive copy. (S024)
- **Test each page on task, evidence and action.** (S024)
  1. **Task:** what changes for this reader? Name the nearest sibling page and what is different here. A changed phrase is not a changed need.
  2. **Evidence:** what makes the answer defensible? Record the source, its date or version, and who verifies it. Never present a planned capability as available.
  3. **Action:** what can the reader do with the answer, on this page? A page that promises setup steps and offers only "book a demo" has postponed the task, not answered it.
- **Repeat the structure, not the answer.** Separate pages earn their place when the facts behind them differ, such as two integrations with different setup steps. A page that only swaps the name is hollow. (S024)
- **City pages that only catch a location search** and send everyone to one place are what Google's doorway policy describes. (S024)
- **The checks before release:** (S024)
  - map every URL (task, nearest sibling, useful difference, inputs, owner);
  - test each template on a well-supported case, a sparse one and an awkward exception;
  - decide what happens when data is missing: withhold the page, never fill it with plausible text;
  - run the sibling-swap test: swap the names between two pages, and if almost nothing is lost, they shouldn't be separate;
  - review claims and metadata (titles, descriptions, structured data, alt text);
  - give each page a decision: publish, combine, hold or drop, with an owner who keeps it current.
- **Sampling can expose a broken template, but it can't certify every page.** If there isn't capacity to review the batch, make the batch smaller. There is no target for "unique text" and no preferred word count. (S024)
- **Let the page count follow the evidence.** Planning 500 pages and finding evidence for 40 tells us where our coverage ends; it is not a copywriting problem. (S024)

## How it applies to WePrepare

**Our data invites several families of pages.** Run the test on each before generating anything. The counts come from the public profile (November 2026). The verdicts are drafts.

| Page family | Reader's task | Evidence we have | What the reader can do on the page | Draft verdict |
|---|---|---|---|---|
| Interview rounds (aptitude, technical, group discussion, HR, viva) | Learn how each round works and how to practise it | One module per round | See how a session runs, with a real example | **Publish.** Few, and clearly distinct |
| Career roles ("63 career roles, read from real job postings") | See what a [role] interview covers and how to prepare | Role definitions drawn from postings; questions mapped to concepts | Read sample questions and what a strong answer covers | **Possible, after the sibling-swap test.** Similar roles (several developer titles) will likely combine into far fewer than 63 |
| Concepts and questions (323 concepts, more than 1,100 questions) | See what is asked about a topic, and what a good answer covers | Team-reviewed questions with key points | Read examples | **Hold.** A business decision first: publishing the bank lets students memorise answers instead of practising, and the questions' origin must be checked |
| Companies and drive formats | What does [company] ask? | Our counts came from one college's data | — | **Drop.** It isn't ours to publish (branding rule of 2026-12-02) |
| Cities or colleges ("placement prep in [city]") | — | Nothing differs by location | — | **Drop.** This is the doorway pattern |

- **Students can sign up directly (decided 2026-12-06; [decision_students_directly_and_through_colleges](../../product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)).** So a role page can end with "start a practice interview for this role". It must still answer the reader's question on the page first, for example with sample questions and what a strong answer covers. Sign-up is the next step, not the answer.
- **Withholding a page when data is missing** is the same rule as the figures file: the build refuses rather than invents (see [page_structure_that_ai_engines_quote](page_structure_that_ai_engines_quote.md)).
- **This is the scale version of rules we already have:** one version per page, for people ([technical_seo_basics_the_build_checks](technical_seo_basics_the_build_checks.md)); hubs and spokes, one job per page ([deep_pages_get_cited_not_the_homepage](deep_pages_get_cited_not_the_homepage.md)); only data that is ours to publish ([one_citable_asset_per_quarter](one_citable_asset_per_quarter.md)).

## Build in from day one

- [ ] **A URL map before any family of pages is generated:** reader task, nearest sibling, useful difference, inputs with date and owner, and a decision (publish, combine, hold or drop).
- [ ] **Templates withhold a page when an essential field is empty.** The build enforces it; no plausible filler.
- [ ] **Every template is tested on a well-supported, a sparse and an awkward case** before it is approved.
- [ ] **Review covers the sibling-swap test and the metadata** (titles, descriptions, structured data, alt text), not only the body text.

## Keep doing after launch

- [ ] When an input changes (a role definition, a round's format), its owner updates or withdraws the affected pages.

## Open questions

- Do we publish questions from the bank at all? It is a business decision (memorisation, and our edge) as well as a question of the bank's origin.
