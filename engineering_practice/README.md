# Engineering practice

How we build: the shape of the system, the code, and how the team works on it.

**Not here:** tests → [testing_and_quality/](../testing_and_quality/). Release pipelines → [deployment/](../deployment/).

## Subtopics

| Folder | For |
|---|---|
| `architecture_and_modularity/` | Module boundaries, shared core, service-to-service contracts |
| `code_organization/` | Repo layout, naming, shared packages, versioning |
| `team_workflow/` | Branches, reviews, pull requests, planning |
| `open_source_practice/` | What well-run open-source projects do that we can copy |

## Notes

### architecture_and_modularity/

| Note | In one line | Matters at |
|---|---|---|
| [the_platform_does_not_know_about_colleges](architecture_and_modularity/the_platform_does_not_know_about_colleges.md) | No account is tied to a college; every total counts everyone, and a placement officer sees two numbers. Separate installations for the pilots, or a college on every identity | before deployment |
