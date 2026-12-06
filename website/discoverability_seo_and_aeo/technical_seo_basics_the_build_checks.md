# Technical SEO basics, checked by the build

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build · **Sources:** [S015](../../SOURCES.md#s015) · **Updated:** 2026-12-06

## What to learn

- **SEO is still the foundation.** AI answers in Google draw on pages that rank. "Without rankings, you rarely enter Google's AI answers at all." (S015)
- **Google says no special AI markup is needed** (as S015 reports it). Its generative features are rooted in core Search ranking: no special markup or separate AI content is required for AI Overviews, and helpful, people-first content wins. Don't chop pages into fragments written for AI, or ship a separate version for AI; that "risks scaled-content spam action". (S015)
- **The basics S015 lists:** (S015)

  | Area | Check |
  |---|---|
  | Headings | One H1 per page; headings in order (H1 → H2 → H3) |
  | Title and description | Title about 50–60 characters; meta description about 150–160 |
  | Opening | The page's main topic named in its first 100 words |
  | Site structure | Important pages within three clicks of home; no orphan pages; descriptive link text |
  | Speed and stability (Core Web Vitals) | LCP under 2.5 s, INP under 200 ms, CLS under 0.1 |
  | Basics | Responsive; HTTPS everywhere |
  | Indexing | Self-referencing canonicals; a clean sitemap; `noindex` only where intended |

  The Core Web Vitals thresholds are Google's published "good" levels.

## How it applies to WePrepare

- **A static public site should meet the speed thresholds easily.** The app is another matter: Deployment_Analysis finding M0 is "The whole app is one 1.9 MB script" (checked 2026-12-06). The app sits behind sign-in and isn't indexed, but students on slow connections feel it. That belongs in `frontend_performance/`, not here.
- **Every row in the table can be checked by the build,** the same way the figures file and the JavaScript-free fetch are. A check that runs on every build doesn't depend on anyone remembering it.
- **Google's guidance and the answer-block advice fit together.** Short answers and question headings are simply clear writing for people. The line we must not cross is a separate, AI-only version of a page.

## Build in from day one

- [ ] **The build checks every public page:**
  - exactly one H1 and headings in order;
  - title and meta description within length;
  - a self-referencing canonical;
  - the page is in the sitemap and linked from at least one other page (no orphans);
  - within three clicks of home.
- [ ] **A Core Web Vitals budget for public pages** (LCP < 2.5 s, INP < 200 ms, CLS < 0.1), measured on every build. The build fails if a page goes over.
- [ ] **One version of each page, for people.** No AI-only variants. Families of pages pass the release gate in [release_gate_for_pages_made_at_scale](release_gate_for_pages_made_at_scale.md).

## Open questions

- Re-read Google's own documentation on AI features at build time, to confirm S015's summary of it.
