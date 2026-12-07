# Allow AI search crawlers; decide about training crawlers separately

> **Category:** website › discoverability_seo_and_aeo · **Matters at:** website build, before deployment · **Sources:** [S011](../../SOURCES.md#s011), [S015](../../SOURCES.md#s015), [S016](../../SOURCES.md#s016), [S035](../../SOURCES.md#s035) · **Updated:** 2026-12-07

## What to learn

- **OpenAI runs two crawlers with different jobs.** (S011)
  - **OAI-SearchBot** crawls for ChatGPT Search: whether a page can appear in its answers.
  - **GPTBot** crawls for possible model training.
  
  "You can allow the former while blocking the latter." For ChatGPT Search, OpenAI recommends allowing OAI-SearchBot and requests from its published IP ranges.
- **robots.txt is not the only gate.** The CDN and the firewall must also let the search crawler and its published IP ranges through. Check that important pages load publicly and that the sitemap lists them. (S011)
- **Bing is not the only way into ChatGPT.** OpenAI describes ChatGPT Search as using third-party search providers and content supplied directly by partners. Check Bing indexing as a separate discovery step, "not as proof of ChatGPT eligibility". (S011)
  - **This corrects S001,** which called Bing "ChatGPT's search partner". Keep registering with Bing, but don't treat it as the ChatGPT check.
- **The sources disagree on which crawlers are which.** S015 says to allow GPTBot, ChatGPT-User, PerplexityBot, ClaudeBot and Google-Extended "if you want citations", and to block only training-only crawlers. But S011, citing OpenAI, describes GPTBot as the training crawler and OAI-SearchBot as the search one. Trust each company's own current documentation over either article. The principle both share: allow search, decide training separately. (S011, S015)
- **Settled: blocking Google-Extended does not remove a page from AI Overviews.** S016 said it would. S035 quotes Google's documentation, updated 24 November 2026: blocking it limits use in other Google AI products, such as the Gemini app, but "doesn't affect a site's inclusion in Search". Appearing in AI Overviews and AI Mode is controlled separately, by the Search generative AI control in Search Console. (S016, S035)
- **Being eligible is not being cited.** Search access makes a page eligible. It does not promise a mention, a citation or a recommendation. (S011)

## How it applies to WePrepare

- **There is nothing to configure yet.** Platform_Shell has no `robots.txt` (checked 2026-12-06), and the public site doesn't exist.
- **Other AI companies split their crawlers in their own ways.** Our caution, to check at build time: S011 covers only OpenAI. Each company publishes its own crawler list. Decide crawler by crawler, from the current lists, never from a remembered one.
- **Training is a separate decision for the team:** may our public marketing pages be used to train models? Search access is clearly in our interest; training access is a choice.
- **The app stays closed whatever we decide.** Student data sits behind sign-in, and no crawler, search or training, should reach app routes. The shell's sign-in fails closed since Platform_Shell #24; keep app routes out of the sitemap and disallowed in robots.txt as well.
- **Some CDNs block AI crawlers by default.** Our caution: check the bot settings of whatever host or CDN we choose, not only robots.txt.

## Build in from day one

- [ ] **robots.txt allows the AI search crawlers** (OAI-SearchBot and the other companies' search crawlers, from their current published lists) on public pages, and disallows app routes.
- [ ] **The training-crawler decision is written down** (GPTBot and the others' training crawlers), with the reason, and robots.txt reflects it.
- [ ] **The CDN and firewall let the allowed crawlers and their published IP ranges reach the public pages.** Checked by fetching a public page the way the crawler would, and by the crawler report in the access logs (see [access_logs_that_show_ai_crawlers](../../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md)).

## Open questions

- Do we allow training crawlers on public marketing pages? A team decision.
