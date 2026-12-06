# Access logs that show AI crawlers, from the first day the site is up

> **Category:** deployment › observability_logs_and_metrics · **Matters at:** before deployment · **Sources:** [S003](../../SOURCES.md#s003) · **Updated:** 2026-12-06

## What to learn

- **AI crawlers are now a normal part of server logs.** "If GPTBot never fetches your new content, it cannot cite you." (S003)
- **The logs are the only direct proof** that an engine can reach a page. Citation checks show the result; the logs show whether the page was even read. (S003)

## How it applies to WePrepare

- **No WePrepare backend writes a log file today.** Deployment_Analysis lists this as H5 ("no repo writes a log file, and none has error tracking"). Crawler visibility is one more reason to close H5, and it applies to the public website's host too, not only the backends.
- **What a log line must hold to answer "did the crawler come, and did it get the page?":** time, path, status code, response size and user agent.
- **Access logs hold personal data** (IP addresses). Keep them only as long as needed, and follow the privacy policy (see [security_and_privacy](../../security_and_privacy/README.md)).

## Build in from day one

- [ ] **The public website's host writes access logs** with time, path, status, size and user agent, kept for a set period.
- [ ] **A simple report:** which AI crawlers fetched which public pages, and with what status.

## Keep doing after launch

- [ ] After publishing or changing a page, check the report: did the AI crawlers fetch it, and get a 200?

## Open questions

- How long do we keep access logs? Decide with the privacy policy.
