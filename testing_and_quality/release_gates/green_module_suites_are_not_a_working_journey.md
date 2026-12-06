# Green module suites are not a working student journey

> **Category:** testing_and_quality › release_gates · **Matters at:** before deployment · **Sources:** [S010](../../SOURCES.md#s010) (applied to engineering) · **Updated:** 2026-12-06

## What to learn

S010 is about marketing vendors, but its failure pattern is general. (S010)
- **Every part optimises the measure it owns, and the whole stays flat.** "Four green dashboards and one flat revenue line."
- **A failure across many owners takes days to diagnose,** because each owner checks its own slice and finds it fine.
- **The fix is one owner and one number across the parts,** not more effort inside each part.

## How it applies to WePrepare

**Our modules are the vendors and the student journey is the revenue line.** Our own history records the pattern more than once (team notes):
- **A stub invented the producer's data shape.** M06's suite stayed green while live notes failed for every resume question.
- **A whole integration was missing.** M13 had no live client for M05, a seam no module's own suite could see.
- **A real browser found UI bugs.** Looking at the UI headless found three bugs that passing suites had missed.

**We already have the one-number test.**
- Deployment_Analysis has a cross-module journey test: `e2e/tests/70-workflows.spec.ts`. It takes one new student through consent, resume, JD, interview, scoring, coverage, mastery, reports, counsellor and companion feed: M04, M01, M02, M06, M13, M24, M16 and M21, then the student's own screens. Each hand-off is checked by its data (header of the test, checked 2026-12-06).
- Its per-repo clearance (CLEARED / BLOCKED) is the module-by-module view. A repo being CLEARED does not mean the journey works.

## Build in from day one

- [ ] **The cross-module student journey is a release gate.** A deploy needs the journey test passing on the release build, not only every repo cleared on its own.
- [ ] **One named owner for the journey.** When it fails, that person diagnoses across modules, rather than each module owner checking their own slice.

## Open questions

- The journey covers eight modules. Which student-facing modules does it leave out (for example M07 coding, M10 aptitude, M14 group discussion, M20 viva, M22 goals)? Decide which must join the gate.
