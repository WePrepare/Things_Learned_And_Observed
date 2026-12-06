# Paid search: optimise for qualified enquiries, not form fills

> **Category:** product_and_growth › go_to_market_and_distribution · **Matters at:** website build (what the form saves), reference (the rest) · **Sources:** [S021](../../SOURCES.md#s021) · **Updated:** 2026-12-06

## What to learn

- **A form fill is not a qualified enquiry.** Ads judged only on form fills get better at finding easy submissions. Ads judged only on closed sales get a signal too late and too rarely. Choose a stage in between that the team labels consistently. (S021)
- **Record each stage as its own conversion,** then choose which one guides bidding. The others are for watching. (S021)
- **Save the link between the click and the enquiry.** That means the Google click ID (GCLID) where there is one, and the time each later stage was reached. Without it, a later sale can't be traced to the ad. (S021)
- **Share only what measurement needs, with disclosure and consent.** Sending Google a hashed email is still sharing customer data; hashing doesn't replace consent. (S021)
- **Group searches into a few fixed themes,** with written rules, so a search isn't moved to make a result look better. (S021)
- **Some searches are hidden.** Google leaves out low-volume ones for privacy. Keep a "not visible" group, and never block a search you can't see by guessing. (S021)
- **Wait for the sales cycle.** Recent weeks always look worse, because their sales haven't happened yet. Compare groups old enough to have finished. (S021)
- **Match the change to the evidence.** (S021)
  - Raise a bid when a theme repeatedly brings qualified enquiries.
  - Block a search only when it is clearly outside our market. First check that the offer or the page isn't the problem.
  - Otherwise keep learning, and write down the next check date.
- **Credit is not cause.** The ad platform shares out credit for a sale; it can't show what would have happened without the ad. (S021; see [ai_search_roi_from_citations_to_revenue](../../website/discoverability_seo_and_aeo/ai_search_roi_from_citations_to_revenue.md))

## How it applies to WePrepare

- **We run no ads, and shouldn't yet.** Pilots come from direct conversations (see [go_to_market_engineer_not_before_product_market_fit](go_to_market_engineer_not_before_product_market_fit.md)).
- **One part belongs in the website's first version:** saving how each enquiry arrived. It costs almost nothing now and can't be recovered later. It is useful without ads too, because it shows which page, forwarded link or AI assistant brought a college.
- **If we ever advertise, two kinds of wrong click are likely.** This is our guess, from the category risk in [make_our_category_unmistakable_to_every_engine](../../website/discoverability_seo_and_aeo/make_our_category_unmistakable_to_every_engine.md):
  - employers searching "AI interview" for a screening tool;
  - students searching for free mock interviews.
  
  The first would fill in forms and never buy. Since 2026-12-06 the second can sign up directly ([decision_students_directly_and_through_colleges](decision_students_directly_and_through_colleges.md)), so whether they are a customer or a cost depends on what students pay.
- **Only business enquiries may ever be sent to an ad platform.** Never student data, hashed or not.

## Build in from day one

- [ ] **The enquiry form saves how the visitor arrived:** the landing page, the referring site, any campaign tags in the link, and the ad click ID if present. The privacy notice says so.
- [ ] **The enquiry log records the date each stage was reached:** enquiry, qualified, demo, pilot, decision.

## Before running any ads

- [ ] "Qualified enquiry" has a written rule, and each stage is its own conversion.
- [ ] Search themes and their rules are written down, including a "not visible" group.
- [ ] Check Google's current way to upload sales outcomes. S021 reports that it moved to the Data Manager API in June 2026; confirm this before building.

## Open questions

- None until we consider ads.
