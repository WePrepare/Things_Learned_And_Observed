# Serve HTML, not JavaScript, to AI crawlers

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build, before deployment · **Sources:** [S001](../../SOURCES.md#s001) · **Updated:** 2026-12-06

## What the sources say

**S001:**
- "Perplexity does not run JS." If content appears only after a script runs, "Perplexity sees a blank page."
- Serve the content as HTML, rendered on the server.
- Keep the pages in `sitemap.xml`. Verify the site in Bing Webmaster Tools (the article calls Bing "ChatGPT's search partner") and in Perplexity's index.
- Keep numbers in the HTML, not in charts drawn by JavaScript.
- Cloudflare 2025 (quoted by S001; unverified): GPTBot crawling rose 305% year on year. "You are being crawled more — but cited only if the page is extractable."

## What it means for WePrepare

Checked 2026-12-06:
- **The product shell is client-rendered.** Platform_Shell is a Vite + React app. Its `index.html` holds an empty `<div id="root"></div>` and one module script. A crawler that does not run JavaScript gets an empty page.
- **That is right for the app, wrong for the public site.** The app sits behind sign-in and should not be indexed. The landing, features, for-colleges and FAQ pages must arrive as finished HTML, so they cannot be screens of the shell as it is today.
- **`Platform_Shell/public/` has only `favicon.png`, `favicon.svg` and `logo.png`.** There is no `robots.txt` and no `sitemap.xml`.
- **The WePrepare GitHub org has no website URL set.**
- **Deployment link.** A static marketing site needs no app server. Per Deployment_Analysis (FINDINGS, blocker B1), the shell's sign-in door currently exists only in the Vite dev server, so the app needs its own production server whatever we decide for the public pages.

## Do this

- [ ] Build the public pages as static HTML, pre-rendered or server-rendered. No text or number may appear only after JavaScript runs.
- [ ] Before launch, fetch every public page without JavaScript (for example with `curl`) and check that the answer text is in the response.
- [ ] Ship `robots.txt` and `sitemap.xml`. Public pages go in the sitemap; app routes stay out of the index.
- [ ] Allow the AI search crawlers on the public pages. Blocking them makes the rest of this folder moot.
- [ ] Register the site in Bing Webmaster Tools and Google Search Console, and submit the sitemap.
- [ ] Set the website URL on the WePrepare GitHub org once the site is live.

## Open questions

- Verify S001's "does not run JS" claim for each crawler we care about, from an independent source or our own server logs.
- Decide whether the public site lives inside Platform_Shell (pre-rendered routes) or as a separate static site.
