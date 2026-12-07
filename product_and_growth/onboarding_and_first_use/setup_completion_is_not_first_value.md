# Setup completion is not first value: measure time to value too

> **Category:** product_and_growth › onboarding_and_first_use · **Matters at:** at launch · **Sources:** [S018](../../SOURCES.md#s018) · **Updated:** 2026-12-07

## What to learn

- **Setup is a milestone; value is an outcome.** A finished checklist, a connected data source and completed training show that work happened, not that the customer's problem is solved. Keep the setup-completion metric (it shows where implementation stalls) and pair it with first value. (S018)
- **The test for a first-value event:** "Would the customer say something changed for the better when this event happened?" A login, page view or tutorial click is a weak substitute. Choose the event that describes the value received, not the button used to get there. S018 cites Amplitude's activation guidance for this. (S018)
- **First value is the earliest meaningful outcome,** not full adoption or proven return. Track later milestones separately: repeat use, wider adoption, business impact. (S018)
- **Define the clock before measuring it.** (S018)
  - Start: one consistent event, such as workspace creation for self-serve or kickoff for an assisted rollout.
  - First value: the first time the agreed outcome happens.
  - Time to value = first value − start. It is a duration.
  - First-value attainment is the companion rate: the share of eligible customers who reach the milestone within a stated window.
  - Never quietly change the start event between cohorts.
- **Decide the unit: a user or an account.** If one person can get value alone, measure users. If the outcome needs a team, measure the account; an administrator's setup action doesn't count. (S018)
- **Segment by the path to value,** without splitting into tiny groups. Where segments have different milestones, compare each with its own baseline. (S018)
- **Show the honest shape.** Report the median and a slow-tail percentile, not only the average. Keep the accounts that haven't reached value yet visible, or a small fast group makes onboarding look healthy. Compare cohorts at the same age, show the sample size, and label cohorts too young to judge. (S018)
- **Read the gaps.** (S018)
  - High completion with low first value means the checklist measures our readiness, not customer progress.
  - If both are low, find the earliest stalled step (see [diagnose_where_a_workflow_first_breaks](../go_to_market_and_distribution/diagnose_where_a_workflow_first_breaks.md)).
  - Check whether customers who reach first value come back. That is a correlation, not proof of cause.

## How it applies to WePrepare

**We have two units, and both need a clock.** The definitions below are drafts, to settle before the pilots.

| | Student (user) | College (account) |
|---|---|---|
| Start | First sign-in | Pilot kickoff |
| Setup events | Consent (M04), resume uploaded (M01), target role or JD chosen | Students invited, placement officer account live |
| First value (draft) | Finishes a first mock interview and gets feedback naming one specific thing to fix | The placement officer first sees something about their batch they can act on. **Not built yet:** today they see two totals |
| Later milestones | A second attempt on the same topic scores higher; weekly practice | Students practising weekly; the college renews |

- **"Finished an interview" alone is a setup-like event.** The feedback that names what to fix is what a student would call value. Our earlier early-warning signal ("the share of pilot students who finish a first mock interview in their first week", in [go_to_market_is_six_decisions_not_a_launch_deck](../go_to_market_and_distribution/go_to_market_is_six_decisions_not_a_launch_deck.md)) should use this first-value event instead.
- **A college has almost nothing to reach first value with today.** A placement officer sees how many students and interviews there were this week, plus any M24 report a student shares. There is no batch report ([the_platform_does_not_know_about_colleges](../../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md)). M24's reports are about one student each. Its default schedule (2nd and 4th Monday, `config.py`) therefore affects the student's wait, up to three weeks for a first report, not a college's. (Corrected 2026-12-07: this note first said M24 reports go to the college.)
- **Derive the timestamps from data the modules already keep.** Use M06's sessions, M13's evaluations and M04's consent records, not a separate tracking layer that can drift from them (the "no hardcoding" rule).
- **The segments that matter:** how the student came (signed up directly, or through a college), college type and size, and the student's target track. A direct student's clock starts at sign-up; a college's at pilot kickoff ([decision_students_directly_and_through_colleges](../go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)).

## Build in from day one

- [ ] **Agree the start and first-value events** for students and for colleges before the first pilot, and write them down. They don't change between cohorts.
- [ ] **A first-value view for the team,** derived from module data:
  - setup completion;
  - first-value attainment within a stated window;
  - median and slow-tail time to first value;
  - students and colleges not yet at value, by cohort age;
  - the count behind every number.
- [ ] **A college sees something it can act on within its first week.** What that is must be decided and built first.

## Keep doing after launch

- [ ] Each month, check whether students who reach first value go on to practise weekly. Treat it as a signal, not proof.

## Open questions

- Is the draft student first-value event right? Ask pilot students what moment first felt useful.
- What would a placement officer act on, without students' names? See [the_platform_does_not_know_about_colleges](../../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md).
