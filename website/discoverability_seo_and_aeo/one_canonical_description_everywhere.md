# One canonical description of WePrepare, used everywhere

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S001](../../SOURCES.md#s001), [S002](../../SOURCES.md#s002), [S003](../../SOURCES.md#s003), [S004](../../SOURCES.md#s004), [S006](../../SOURCES.md#s006), [S011](../../SOURCES.md#s011) · **Updated:** 2026-12-06

## What to learn

- **Use one description of the company everywhere.** Pages can take different shapes for different engines, but the description stays word for word the same. Every engine relies on this consistency. (S001)
- **"Everywhere" means across the whole web, not only our own site.** Every profile, listing and directory that describes us should say the same thing. This is one of the three things AEO adds on top of SEO. (S002)
- **The description must name the category in words no engine can misread.** If engines disagree on what we are, consistency only spreads the confusion. See [make_our_category_unmistakable_to_every_engine](make_our_category_unmistakable_to_every_engine.md). (S004)
- **Name the people the same way too.** Answer engines resolve entities, not strings. Name the company, the authors and their credentials identically on our site, LinkedIn and every directory. Then the model attaches every mention to one confident entity. (S003)
- **Five versions of us means no citation.** "If an LLM reads five versions of you, it cites none." If there is only a week, fix the one-line description everywhere before publishing anything new. (S006)
- **Where it goes:** the homepage, the About page, LinkedIn, Crunchbase and directory listings. On the site, Organization and Person schema back it up. (S006)
- **When sources conflict, the engine hedges or leaves us out.** Identical name, description and core facts across the site, LinkedIn, review sites, Crunchbase and press give the model one clear signal. "It's about the profile being identical everywhere." (S011)
- **The audit takes a day.** Search the brand name, the product names and the founders' names on every platform. Make every description, title and category tag identical. (S011)
- **Name the organization clearly, early on each page.** Say plainly who stands behind the page: an About section or a clear byline. (S001)

## How it applies to WePrepare

- **A candidate line already exists.** The WePrepare GitHub org's description, checked 2026-12-06, reads: "Meet the panel before the panel. AI interview practice for campus placements."
- **We already have four versions (checked 2026-12-06):**
  - the GitHub org line above;
  - Platform_Shell's page title, "AI Interviewer";
  - its meta description: "Placement prep: mock interviews that adapt to your resume, your courses and the company you are applying to.";
  - the opening line of demo video draft 6: "Placement prep that pushes back."
  
  Settle one before the website ships.
- The website, the GitHub org, LinkedIn, the pitch deck and any directory listing should all use the same sentence, word for word.
- **The founders' names must match everywhere too.** Use them exactly as on the GitHub org page: Ansh Bajpai, Abhinav Nair, GS Adithya Krishna (Adithya with the "h").
- **Our name is an ordinary phrase ("we prepare"),** so writing it identically everywhere matters even more. One word, capital W and P, never "We Prepare". That way engines and search tools can tell the company from the phrase. See the branded-search view in [ai_search_roi_from_citations_to_revenue](ai_search_roi_from_citations_to_revenue.md).
- The branding rules carry over:
  - The name is always "WePrepare".
  - No college name.
  - Never "final-year project".

## Build in from day one

- [ ] **Settle one canonical description** of one or two sentences.
- [ ] **Store it in one place in the site's config.** The meta description, link-preview tags, Organization schema, footer and About section all read it from there.
- [ ] **Generate Organization and Person schema from that same config,** on every page.

## At launch

- [ ] Use the same sentence on the GitHub org, LinkedIn, Crunchbase, directory listings and the pitch deck.
- [ ] Run the entity audit: search "WePrepare", the founders' names and any product names on each platform, and make every description, title and category identical.

## Open questions

- Is the org line the canonical description, or only a tagline that needs a fuller sentence for the website? Decide at website build.
