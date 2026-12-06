# Serve HTML, not JavaScript, to AI crawlers

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build, before deployment · **Sources:** [S001](../../SOURCES.md#s001), [S002](../../SOURCES.md#s002), [S003](../../SOURCES.md#s003) · **Updated:** 2026-12-06

## What to learn

- **This is the base of all AI-search work, and it is plain good SEO.** Crawlable, server-rendered, technically clean pages come first; the AI-specific work sits on top. (S002) See [aeo_builds_on_seo_fundamentals](aeo_builds_on_seo_fundamentals.md).
- **Being reachable is one of the strongest citation factors.** Engines cite pages they can reach and that already rank. (S003)
- **AI crawlers may not run JavaScript.** A page whose text appears only after a script runs can look blank to them. S001 says this of Perplexity: "If content appears after script, Perplexity sees a blank page."
- **Render public pages to HTML** on the server or at build time. (S001)
- **Keep numbers and tables in the HTML,** not in charts drawn by JavaScript. (S001)
- **Help the engines find the pages.** (S001)
  - List the pages in `sitemap.xml`.
  - Register the site with Bing Webmaster Tools. S001 calls Bing ChatGPT's search partner. S011 corrects this: Bing is one discovery route, not the ChatGPT check. ChatGPT Search needs OAI-SearchBot allowed (see [allow_ai_search_crawlers_decide_training_separately](allow_ai_search_crawlers_decide_training_separately.md)).
  - Make sure the site appears in Perplexity's index.

## How it applies to WePrepare

Checked 2026-12-06:
- **The product shell is client-rendered.** Platform_Shell is a Vite + React app. Its `index.html` holds an empty `<div id="root"></div>` and one module script. A crawler that does not run JavaScript gets an empty page.
- **That is right for the app, wrong for the public site.** The app sits behind sign-in and should not be indexed. The landing, features, for-colleges and FAQ pages must arrive as finished HTML, so they cannot be screens of the shell as it is today.
- **`Platform_Shell/public/` has only `favicon.png`, `favicon.svg` and `logo.png`.** There is no `robots.txt` and no `sitemap.xml`.
- **The WePrepare GitHub org has no website URL set.**
- **Deployment link.** A static marketing site needs no app server. Per Deployment_Analysis (FINDINGS, blocker B1), the shell's sign-in door currently exists only in the Vite dev server, so the app needs its own production server whatever we decide for the public pages.

## Build in from day one

- [ ] **Public pages are static HTML,** pre-rendered or server-rendered. No text or number may appear only after JavaScript runs.
- [ ] **A build check for JavaScript-free pages.** It fetches every public page without JavaScript and fails if the page's answer text is missing.
- [ ] **The build generates `robots.txt` and `sitemap.xml`** from the list of public pages, so a new page is never left out.
  - App routes stay out of the index.
  - AI search crawlers are allowed on the public pages. Blocking them makes the rest of this folder moot. Which crawlers, and the separate decision on training crawlers: [allow_ai_search_crawlers_decide_training_separately](allow_ai_search_crawlers_decide_training_separately.md).

## At launch

- [ ] Register the site in Bing Webmaster Tools and Google Search Console, and submit the sitemap.
- [ ] Set the website URL on the WePrepare GitHub org.

## Keep doing after launch

- [ ] Check the crawler report: which AI crawlers fetch the pages, and do they get the content? See [access_logs_that_show_ai_crawlers](../../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md).

## Open questions

- Decide whether the public site lives inside Platform_Shell (pre-rendered routes) or as a separate static site.
