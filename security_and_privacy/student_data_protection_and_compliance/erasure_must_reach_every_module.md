# A student's erasure must reach every module that holds their data

> **Category:** security_and_privacy › student_data_protection_and_compliance · **Matters at:** before deployment · **Sources:** [S008](../../SOURCES.md#s008) · **Updated:** 2026-12-07

## What to learn

- **What an agent remembers belongs in our database,** with retention and deletion wired, "never in the model alone." (S008)
- **Retention and deletion are day-one guardrails,** listed with allowlists, caps and approvals. They are not a later cleanup. (S008; see [agent_guardrails_from_day_one](../../ai_and_llm/safety_and_guardrails/agent_guardrails_from_day_one.md))

## How it applies to WePrepare

Checked 2026-12-06 by searching each backend for DELETE routes. Deletion done another way (an admin script, a database cascade) would not show up, so treat this as a lead to confirm.

| Module | Student data it holds | Candidate-level deletion found |
|---|---|---|
| M04 Memory | Skill graph, episodic memory, photo | **Yes.** `DELETE /v1/candidates/{id}/memory` (full hard delete, or withdraw one purpose) and `/photo`, tagged "rights" |
| M01 resume-ingestion | Resumes | **Yes.** Deletes a resume and a candidate's resume library |
| M06 Mock_Interview_Engine | Interview sessions, transcripts | No; only library entries and plan segments are deletable |
| M13 Evaluation_Engine | Scores and evaluations | No DELETE route found |
| M16 Counselor | Counselor conversations | No DELETE route found |
| M21 Rovix | Companion state | Only feed items and announcements are deletable |

- **M04's full delete does not tell other modules.** Its `delete_memory` removes M04's own rows; we found no event or call to other modules. So one request to M04 leaves transcripts, scores and counselor conversations behind.
- **The app's "Delete everything" button calls only that delete.** The answers stay in M06 and the marks in M13, although the page says every mark and answer is removed (checked 2026-12-07; [what_the_app_tells_students_must_be_true](what_the_app_tells_students_must_be_true.md)).
- **India's data protection law (the DPDP Act) gives people a right to have their data erased.** Confirm the exact obligations when the privacy policy is written.
- **Direct students need to delete their own account.** Since 2026-12-06 students can sign up without a college ([decision_students_directly_and_through_colleges](../../product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)), so there is no college to ask on their behalf.
- **The privacy policy must not promise what the code can't do.** If it promises deletion, every module must actually delete.
- **This table covers six modules.** The others that store student data need the same check.

## Build in from day one

- [ ] **One erasure request reaches every module that holds the student's data,** and each confirms it. A test creates a student across modules, erases them, and proves nothing is left.
- [ ] **A retention period for each kind of student data,** enforced by a scheduled job, not by a promise.

## Open questions

- Which other modules store student data (M07, M10, M14, M17, M20, M22, M24, …)? Extend the table.
- What does the DPDP Act require on erasure timing and confirmation? Settle it with the privacy policy.
