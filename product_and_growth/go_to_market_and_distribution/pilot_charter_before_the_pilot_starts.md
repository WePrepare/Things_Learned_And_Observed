# Agree a one-page pilot charter before the pilot starts

> **Category:** product_and_growth › go_to_market_and_distribution · **Matters at:** at launch · **Sources:** [S022](../../SOURCES.md#s022) · **Updated:** 2026-12-07

The copyable charter is [_templates/pilot_charter_for_a_college.md](../../_templates/pilot_charter_for_a_college.md).

## What to learn

- **"The pilot went well" is not a decision.** A pilot is useful only if both sides agree beforehand what question it tests, what evidence answers it, and what happens at the end. (S022)
- **Start from the decision, not the features.** Ask "can this solve this problem, for these users, under these conditions?", not "let's test the features". (S022)
- **Put eight things on one page before any access or data is shared:** (S022)
  1. the decision to make at the end;
  2. the question being tested;
  3. what is in scope and what is out;
  4. what happens today, and how the pilot is measured;
  5. the must-pass conditions, the targets, and what counts as inconclusive;
  6. who runs it, who judges it, and who decides;
  7. limits on data, access, cost, support and changes;
  8. start and review dates, early-stop rules, and what happens to data and access afterwards.
- **Make success possible to miss.** A good criterion has a measure, a threshold, a source, a time window and an owner. "Users like it" has none. (S022)
- **Choose one main outcome and a few must-pass conditions.** A connected system shows that setup happened, not that the problem is solved. (S022)
- **Too little evidence is inconclusive.** It is neither a pass nor a failure. (S022)
- **Fit the length to the question.** Set the dates, and also the minimum evidence needed. (S022)
- **An extension answers one open question,** with an owner and a final decision date. It doesn't rescue a pilot with no finish line. (S022)
- **End with one of three decisions: scale, extend or stop.** Success in one group supports a decision about that group; it doesn't prove the same everywhere. (S022)

## How it applies to WePrepare

**We can't honestly sign a charter today.** Checked 2026-12-06:

| The charter would say | Where we stand |
|---|---|
| Students sign in securely | **Not ready.** Deployment_Analysis B1 is open (sign-in exists only in the development server) and B2 is partial |
| Data is deleted at the end | **Not ready.** M06, M13 and M16 have no way to delete a student that we could find (see [erasure_must_reach_every_module](../../security_and_privacy/student_data_protection_and_compliance/erasure_must_reach_every_module.md)) |
| A batch of N students practises every week | **Depends on the model plan.** One free Groq account covers about 3–4 fifteen-minute interviews a day, shared with group discussions and vivas (`deployment_&_expected_cost.md`). That is roughly 25 a week |
| The placement officer sees how the batch is doing | **Not built.** They see two totals and any report a student shares; there is no batch report ([the_platform_does_not_know_about_colleges](../../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md)) |

- **Our public profile already promises how the pilot runs.** "A six-week pilot … Faculty review the questions and check the scores against human raters before students see a single number." The charter must include that step, or the profile must change.
- **The charter must say where student answers are processed,** not only where they are stored. The interviewer and the scorer send answers to hosted model APIs (Groq and NVIDIA; see [lead_with_the_buyers_situation_then_the_mechanism](../positioning_and_messaging/lead_with_the_buyers_situation_then_the_mechanism.md)). It must name voice separately: recorded answers go to a speech provider ([where_student_data_goes_outside_our_servers](../../security_and_privacy/student_data_protection_and_compliance/where_student_data_goes_outside_our_servers.md)).
- **Never write a student number into a charter before the model plan is settled.** On the free plan, 25 students with one short interview a week would use all of it.
- **Don't promise placement results.** A pilot of a few weeks can't show them. Measure practice, first value, and the placement officer's own judgement.
- **The person who runs the pilot may not be the one who decides.** The placement officer gives the evidence; management may approve. Name both.
- **A pilot that stops is still useful.** Follow it with the interview in [ask_the_colleges_that_say_no](../user_research/ask_the_colleges_that_say_no.md).

## Before the first pilot

- [ ] B1 and B2 are closed, so real students can sign in safely.
- [ ] A student's data can be deleted from every module, and we have tested it.
- [ ] The model plan supports the agreed number of students and interviews a week, with room to spare.
- [ ] The charter is filled in and agreed by both sides before any account is created or data is shared. No field is left blank.

## Keep doing after launch

- [ ] Review each pilot on its agreed date, and record scale, extend or stop with the evidence. An extension names one question and a final date.

## Open questions

- Which model plan do the pilots run on: our paid account, or the college's own key?
- Who reviews the charter's data terms? It doesn't replace a legal or privacy review.
