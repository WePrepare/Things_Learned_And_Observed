# Testing and quality

How we know a release works before users find out it doesn't.

**Not here:** the release pipeline itself → [deployment/](../deployment/). Our own test results → WePrepare/Deployment_Analysis.

## Subtopics

| Folder | For |
|---|---|
| `end_to_end_tests/` | Browser tests of whole user journeys |
| `api_and_contract_tests/` | API checks, contracts between modules, fuzzing |
| `load_and_performance_tests/` | Load, soak and latency tests |
| `release_gates/` | What must pass before a release ships |

## Notes

### release_gates/

| Note | In one line | Matters at |
|---|---|---|
| [green_module_suites_are_not_a_working_journey](release_gates/green_module_suites_are_not_a_working_journey.md) | Per-module green is not a working platform; the cross-module student journey is the release gate, with one owner | before deployment |
