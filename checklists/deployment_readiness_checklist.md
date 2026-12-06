# Deployment readiness checklist

Actions the notes call for before WePrepare goes to production. Each item links to the note that explains why.

This list holds only what we learned from reading. The blockers our own tests found (B1–B5 and the rest) are tracked in WePrepare/Deployment_Analysis, `FINDINGS.md`, and are not copied here.

## Hosting

- [ ] The public website is served as static files, separate from the app's servers. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
