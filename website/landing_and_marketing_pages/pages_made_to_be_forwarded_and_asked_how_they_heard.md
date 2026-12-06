# Pages made to be forwarded on WhatsApp, and a form that asks how they heard

> **Category:** website › landing_and_marketing_pages · **Matters at:** website build · **Sources:** [S006](../../SOURCES.md#s006), [S007](../../SOURCES.md#s007), [S016](../../SOURCES.md#s016) · **Updated:** 2026-12-06

## What to learn

- **In India, evaluation happens on WhatsApp.** Links, PDFs and voice notes circulate outside any analytics. A buyer may forward an AI answer to a WhatsApp group. (S006)
- **The champion forwards an internal note to whoever signs.** Discovery includes "the internal note a champion forwards to finance". (S006)
- **Much of the journey is invisible.** The comparison that decided a visit leaves no trace, and the visit arrives as direct traffic or a search for the brand name. (S006)
- **Ask people how they heard about us.** Add "How did you first hear about us?" to forms and discovery calls. AI assistants show up in those answers months before they show up in dashboards. (S006)
- **How the field is designed decides the quality of the answers.** (S007)
  - Use a dropdown plus a free-text box, with an explicit AI-assistant option.
  - Ask the same question on every sales call; spoken answers are more complete than form answers.
  - Expect bias: people pick the first option and give vague answers, and the answer names the touch they remember, not necessarily the one that mattered. Use it alongside tracked data, never alone.
- **Recommendations travel through networks.** One industry cluster or community can set the default shortlist for dozens of buyers. (S006; see [founding_cohort_free_for_honest_feedback](../../product_and_growth/go_to_market_and_distribution/founding_cohort_free_for_honest_feedback.md))

## How it applies to WePrepare

- **Our champion is the placement officer, forwarding to the principal or management.** They need something that survives being forwarded: a link with a proper preview, and a one-page brief.
- **Link previews today (checked 2026-12-06).**
  - Platform_Shell's `index.html` has no Open Graph tags.
  - Its title is "AI Interviewer", the ambiguous category (see [make_our_category_unmistakable_to_every_engine](../discoverability_seo_and_aeo/make_our_category_unmistakable_to_every_engine.md)).
  - A forwarded link shows only that title and the shell's description.
- **Our enquiry path is a mailto today** ("Business enquiries" on the GitHub profile). It asks nothing about how people heard of us.

## Build in from day one

- [ ] **Every public page has link-preview tags** (Open Graph title, description, image). They are generated from the page's own content and the canonical description, so a link forwarded on WhatsApp shows a clear card.
- [ ] **A one-page brief for management,** as a web page and a PDF from the same source, that a placement officer can forward. It is open to everyone, not behind a form: "AI cannot cite what it cannot read" (S016). It holds the one-liner, the three pillars with proof, and how a college starts.
- [ ] **The enquiry form asks "How did you first hear about us?"**
  - It is a dropdown plus free text.
  - The options include an AI assistant (ChatGPT, Perplexity, other), search, a colleague at another college, WhatsApp, and other.
  - The options are shown in shuffled order to blunt first-option bias. The shuffling is our addition, not S007's.
  - The answer is saved to the enquiry log with the date (see [ai_search_roi_from_citations_to_revenue](../discoverability_seo_and_aeo/ai_search_roi_from_citations_to_revenue.md)).

## Keep doing after launch

- [ ] Ask "How did you first hear about us?" on every discovery call too, and log the answers next to the form's.

## Open questions

- Should the app shell's title and description change too? They show whenever a student shares an app link.
