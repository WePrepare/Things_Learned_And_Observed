# llms.txt and other machine-readable files

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S015](../../SOURCES.md#s015) · **Updated:** 2026-12-06

## What to learn

- **Ship machine-readable files.** S015 recommends two: (S015)
  - `/llms.txt`: what we do, with links to the key pages;
  - `/pricing.md`: tiers and limits.
- **Keep pricing on a public, indexable page,** because "agents skip what they cannot parse". (S015)
- **Keep the entity consistent everywhere,** including the one-line descriptor, pricing and contact details. (S015)

## How it applies to WePrepare

- **`/pricing.md` conflicts with an existing decision.** The rule since 2026-12-02 is no prices on any public page; commercial questions go to Business enquiries. We ship no `/pricing.md`, and pricing stays internal, unless the team changes the rule. This is the third source to push for public pricing (S001's "how much" question, S002's free founding cohort, and now S015); S023 makes it four, listing pricing among the details comparing buyers come for. Record that pressure, but don't act on it alone.
- **`llms.txt` is a proposal, not a standard every engine reads.** Our caution: whether any major engine actually uses it is unclear. It costs almost nothing if the build generates it from the canonical description and the page list. Then it can never drift from the site.
- **Contact details belong in the consistent entity too.** That means the same business-enquiry address everywhere (GitHub profile, website, LinkedIn).

## Build in from day one

- [ ] **The build generates `/llms.txt`** from the canonical description and the list of public pages, never by hand.
- [ ] **The business-enquiry contact comes from one config value,** used on every page and in Organization schema.

## Open questions

- Is the no-prices rule still right, now that three sources push the other way? A team decision; the notes don't decide it.
