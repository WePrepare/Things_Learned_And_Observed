# Page structure that AI engines quote: answer first, tables, sourced claims

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S001](../../SOURCES.md#s001), [S002](../../SOURCES.md#s002), [S003](../../SOURCES.md#s003), [S011](../../SOURCES.md#s011), [S015](../../SOURCES.md#s015) · **Updated:** 2026-12-06

## What to learn

- **Write for people first. Never make a separate version for AI.** Per S015, Google says helpful, people-first content wins, and chopping pages into AI-bait fragments, or shipping an AI-only version, risks spam action. Everything below is clear writing for people that also happens to be easy to quote. (S015)
- **Citations, statistics and expert quotes raise visibility; keyword stuffing lowers it.** S015 reports this from research on Perplexity. (S015)
- **Write in chunks, not pages.** Engines quote a section, not a whole page, so every section must make sense on its own. (S002)
- **Open every section with the answer.** (S001)
  - Right after each heading, put a short block that answers the question on its own, with no warm-up. S001 suggests 40–60 words; treat that as a starting point.
  - The test: if someone screenshots only that block, it should answer the question.
  - The detail and the proof go below it.
  - **The sources differ on length.** S001 wants a 40–60 word answer block. S011 wants a 1–2 sentence answer up front, inside a citable unit of roughly 130–170 words: claim, evidence, data, implication. Read them together: the short answer opens the unit, and the unit supports it. (S011)
  - **The opening third of a page matters most.** Most citations come from it, so the page shouldn't open with background. Keep paragraphs to two or three sentences. (S011)
  - Write the answer in short, plain sentences, without a pile of qualifiers. Put it in text, never only inside an image. The most common failure is an answer buried in paragraph six. (S003)
- **Put comparisons in real HTML tables.** (S001)
  - Use a `<table>`, not bullet lists or `Name: value` lines. A model can lift a table row cleanly; a list reads as loose text.
  - Make sure the site generator outputs a real `<table>`.
  - Use tables for comparisons and numbered lists for processes. (S003)
- **Back every claim with a named source and a date.** (S001)
  - Put the link right next to the claim.
  - A vague claim ("usage is growing") gets skipped. A specific claim with a date and a source gets cited.
  - One unsupported superlative weakens the whole page.
- **Write headings as the questions people actually ask, follow-ups included.** (S001)
  - The follow-ups are the ones like "how much", "X vs Y" and "is it worth it".
  - A page that answers only "what is it" wins the first question and loses the next ones.
  - Each answered question is one more place to be cited.
  - S002 is written this way: every heading is a question the reader already has ("So how do you actually pick?").
  - Take the questions from real sources, not from our guesses: Google's "People also ask", Reddit, and conversations with chatbots. Write "Can AEO work without a big budget?", not "Budget considerations". (S003)
- **Mistakes to avoid:** (S001)
  - A long guide with no short answer blocks.
  - A list where a table belongs.
  - Old figures on a page with a new date.
- **Short answers and depth on the same page.** Put short blocks first for engines that lift answers, and depth below for engines that reward thoroughness. (S001)

## How it applies to WePrepare

- **Conflict with an existing decision.** S001 says to answer "how much". WePrepare's rule since 2026-12-02 is no prices on any public page; commercial questions go to Business enquiries.
  - The cost question either gets an answer that names no price, such as who to contact, or it is left out.
  - The no-prices rule stands unless the team changes it.
- **Our own claims need a source and a date too.** Example: "measured November 2026" next to a latency figure.
  - Our measured numbers come from `performance_evaluation.md`, whose method reproduces them.
  - Counts that came from a partner college's data are not ours to claim (branding rule of 2026-12-02).
- **Comparisons we would make belong in tables.** For example: WePrepare vs recorded mock interviews vs human mock panels. Comparison material already exists locally in `competitor_review.html` and `comparison_with_cracked.md` (Company_Guider working folder, untracked).
- **Our questions have to be collected by hand.** No module stores the questions students ask: Rovix's (M21) only tables are Companion, FeedItem and Announcement (checked 2026-12-06). Collect them instead:
  - from calls with placement officers;
  - from students in pilots;
  - from "People also ask" on our topics.
- **Draft question headings**, our ideas to finalize at website build:
  - What is WePrepare?
  - How is it different from practicing with recorded questions?
  - How does a college roll it out?
  - What happens to a student's data?

## Build in from day one

- [ ] **A section template that forces answer-first.** Every section has a question heading, a short answer that stands on its own, then the detail. The answer is a required field, so no page can ship without one.
- [ ] **A comparison component that renders a real HTML `<table>`.** Every comparison on the site uses it. Processes are numbered lists.
- [ ] **Every answer is in text.** No answer, figure or claim appears only inside an image.
- [ ] **One figures file for the whole site.**
  - Every figure has its value, source link and date.
  - Pages read figures from this file, never type them in, and show the source and date next to each figure.
  - The build fails if a figure has no source or no date.
- [ ] **Question headings, follow-ups included.** The first pages ship with them. The cost question is answered without a price.

## Open questions

- None yet.
