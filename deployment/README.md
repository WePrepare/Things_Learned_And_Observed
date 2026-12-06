# Deployment

Putting WePrepare in front of real users: where each part runs, how it is released, how we watch it, and what it costs.

**Not here:** sign-in, roles, secrets and data protection → [security_and_privacy/](../security_and_privacy/). How we test before release → [testing_and_quality/](../testing_and_quality/).

## Subtopics

| Folder | For |
|---|---|
| `hosting_and_servers/` | Where each service runs, static vs app hosting, regions, production servers |
| `environments_and_configuration/` | Dev, staging, production; environment variables; config per environment |
| `ci_cd_and_releases/` | Build pipelines, release process, rollbacks |
| `databases_and_migrations/` | Moving from SQLite, schema migrations, connection handling |
| `observability_logs_and_metrics/` | Logs, metrics, tracing, alerts, uptime checks |
| `scaling_and_load/` | Concurrency, queues, caching, what breaks first under load |
| `backups_and_recovery/` | Backups, restore drills, disaster recovery |
| `infrastructure_cost/` | Server, bandwidth and model-API cost at our scale |

## Notes

### observability_logs_and_metrics/

| Note | In one line | Matters at |
|---|---|---|
| [access_logs_that_show_ai_crawlers](observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md) | The public site's host logs time, path, status, size and user agent, so we can see whether AI crawlers read each page; one more reason to close H5 | before deployment |
