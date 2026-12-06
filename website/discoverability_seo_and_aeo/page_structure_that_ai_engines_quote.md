# Page structure that AI engines quote: answer first, tables, sourced numbers

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S001](../../SOURCES.md#s001) · **Updated:** 2026-12-06

## What the sources say

**S001:**
- **Open every section with the answer.** Right after every H2, put a 40–60 word block that answers on its own, with no intro. "If you screenshot just that block, it should satisfy the query." Detail follows below it.
  - Bad: "Perplexity is a complex engine that considers many things…"
  - Good: "Perplexity cites pages that answer in a 40-60 word self-contained block, then prove it with a table and 3+ sourced facts. Authority helps, but freshness and extractability decide whether you enter the inline citations."
- **Put every comparison in a real HTML `<table>`.** Bullet lists and `**Name:** value` lines read as plain text to the model, and "LLMs cut a `<table>` row trivially."
  - Per Surfer SEO 2025 (quoted by S001; unverified), pages with tables are cited 47% more in Perplexity than text-only pages.
  - Make sure the site generator outputs a clean `<table>`.
- **Give every claim a number with a source and a date.** Use at least 3 credible external sources and link each one next to its number.
  - "AI search traffic is growing" gets skipped. "Per Similarweb Q1 2026, Perplexity handles 100M+ queries/month" gets cited.
  - Perplexity checks facts before it cites. One unsourced superlative undermines the whole page.
- **Write H2s as the questions buyers ask, follow-ups included:** "how much", "X vs Y", "is it worth it". A page that answers only "what is" wins the first prompt and loses the next three. Each FAQ is a second surface that can be cited.
- **Mistakes the article names:**
  - A 3,000-word guide with no short answer blocks cannot be extracted. A 400-word competitor with a table wins.
  - Six tools listed as bullets get ignored; the same six in a table with pricing and use case get cited.
  - Old numbers on a page with a new date get filtered out. Update them or remove them.
- **Keep one description, change the shape.** Keep a single description of the company everywhere (see [one_canonical_description_everywhere.md](one_canonical_description_everywhere.md)). Write depth for ChatGPT and short, fresh blocks for Perplexity.

## What it means for WePrepare

- **Conflict with an existing decision.** S001 says to answer "how much". WePrepare's rule since 2026-12-02 is no prices on any public page; commercial questions go to Business enquiries.
  - The cost question either gets an answer that names no price, such as who to contact, or it is left out.
  - The no-prices rule stands unless the team changes it.
- **Every number on our site needs a source and a date, our own numbers included.** Example: "measured November 2026" next to a latency figure.
  - Our measured numbers come from `performance_evaluation.md`, whose method reproduces them.
  - Counts that came from a partner college's data are not ours to claim (branding rule of 2026-12-02).
- **Comparisons we would make belong in tables.** For example: WePrepare vs recorded mock interviews vs human mock panels. Comparison material already exists locally in `competitor_review.html` and `comparison_with_cracked.md` (Company_Guider working folder, untracked).
- **Draft question-shaped H2s**, our ideas to finalize at website build:
  - What is WePrepare?
  - How is it different from practicing with recorded questions?
  - How does a college roll it out?
  - What happens to a student's data?

## Do this

- [ ] Open each section with a 40–60 word answer that stands alone.
- [ ] Put every comparison in an HTML `<table>`.
- [ ] Put a source and a date next to every number, our own numbers included.
- [ ] Write H2s as the questions people ask. Answer the cost question without a price.

## Open questions

- Is 40–60 words right for our pages, or the vendor's house style? Look for an independent source.
