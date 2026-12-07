# Lead with the buyer's situation, then the mechanism, the evidence and the limit

> **Category:** product_and_growth › positioning_and_messaging · **Matters at:** website build · **Sources:** [S023](../../SOURCES.md#s023) · **Updated:** 2026-12-07

## What to learn

- **Describe a situation, not a category.** "An integrated platform for modern finance teams" names a category. "Your team is chasing invoice approvals across email, and nobody can see who is holding up payment" names a moment a buyer can recognise, check, and confirm or reject. (S023)
- **Find the problem in the buyer's own words.** Ask about the last time it happened, not a leading question. (S023)
  - What were you trying to finish?
  - Where did it slow down or break?
  - What did you do instead?
  - Who else had to get involved?
  - What happened as a result?
  
  "Would better visibility help?" invites an easy yes. Keep their wording; polishing it removes the detail that made it real. One vivid complaint is a clue, not proof that a market shares the problem.
- **Give the consequence without inventing urgency.** Keep three things apart: what we know, what we infer, and what we don't know. Let a cost calculator use the buyer's own inputs, with the assumptions shown. Value isn't only money: time, effort and anxiety count too. Say who the product isn't worth it for. (S023)
- **Make the solution answer the problem just described.** Features are the mechanism, not the opening argument. (S023)

  | Part | What it holds |
  |---|---|
  | Situation | What the buyer recognises |
  | Consequence | What to investigate, not to assume |
  | Mechanism | How the product addresses that cause |
  | Evidence | Something the buyer can inspect |
  | Limit | What it can't do |

- **Match the evidence to the claim.** (S023)
  - A capability claim needs the workflow or the documentation.
  - An outcome claim needs the starting point, what changed, the period and the conditions.
  - An estimate needs the calculation, labelled as an estimate.
  
  Where evidence is missing, narrow the claim: "see which approval is waiting and who owns it", not "eliminate payment delays".
- **Keep the thread from first message to next step.** The page continues the situation the first message named, and the next step helps the buyer investigate that same issue. (S023)
- **Don't make a comparing buyer read the problem again.** Someone already comparing tools wants the details they came for: integration, setup, pricing. (S023)
- **Five questions before publishing anything:** (S023)
  1. Would the buyer recognise a real situation here?
  2. Is the consequence supported?
  3. Does the solution address the stated cause?
  4. Can the buyer inspect the evidence?
  5. Are the limits clear?

## How it applies to WePrepare

**Our public GitHub profile already leads with the problem** (`WePrepare/.github`, profile/README.md, checked 2026-12-06). "Placement season is decided in a room students have never been in" opens four problems, and each has its own answer:

| Problem on the profile | Mechanism that answers it |
|---|---|
| Mocks don't scale | A panel that hands over and cuts in |
| Feedback is generic | Feedback that quotes the student's own words |
| GDs and vivas need people | Group discussion with AI participants; a viva on the student's own slides |
| Tools don't talk | One memory across every round |

**The five questions, run on what we say today:**

1. **Recognisable?** Yes, for placement officers. But the wording is ours. Confirm it in their words in the pilot interviews (see [positioning_sprint_from_interviews_to_a_tested_one_liner](positioning_sprint_from_interviews_to_a_tested_one_liner.md)).
2. **Consequence supported?** "Most students meet their first panel on the day it counts" is an inference; we have no measure of "most". Say "many", or find a source.
3. **Mechanism answers the cause?** Yes. Each problem maps to a section, as in the table above.
4. **Evidence inspectable?** For capabilities, yes: the numbers are measured (November 2026), such as 342 of 342 assessments quoting the student's words. **Two outcome claims have no evidence yet:**
   - the banner's "so the real room stops being frightening";
   - the demo video's closing "you walk in ready".
   
   Narrow both until the pilots give proof. For example: "you'll have faced a panel's follow-up questions before the real one".
5. **Limits clear?** Mostly. The profile says where competitors lead (real users, question-bank size, Hindi, phone apps). **One claim needs a limit:** "Your data stays with you. WePrepare runs on servers the college controls." That is true for where data is stored. But the interviewer (M06) and the scorer (M13) send student answers to hosted model APIs (Groq and NVIDIA; checked in their code and Platform_Core's `models.py`, 2026-12-06). Spoken answers are also sent, as recorded audio ([where_student_data_goes_outside_our_servers](../../security_and_privacy/student_data_protection_and_compliance/where_student_data_goes_outside_our_servers.md)). Say what is stored where, and what is sent to which provider. Students who sign up directly aren't on a college's servers at all, so the claim can't be made to them ([decision_students_directly_and_through_colleges](../go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)).

- **Value isn't only money.** For a placement officer it is time and effort. For a student it is facing the room less afraid, though that is an outcome we must still show.
- **For buyers already comparing,** give the facts directly: what a college sets up, which rounds are covered, where data is stored and processed. Pricing stays behind Business enquiries under the no-prices rule. S023 is the fourth source to list it among what comparing buyers want (see [llms_txt_and_machine_readable_files](../../website/discoverability_seo_and_aeo/llms_txt_and_machine_readable_files.md)).

## Build in from day one

- [ ] **Every page opens with a situation in the buyer's own words,** taken from interview notes, followed by mechanism, evidence and limit.
- [ ] **Every claim is labelled capability, outcome or estimate,** and links to evidence of that kind. Outcome claims wait for pilot evidence.
- [ ] **The five questions are a review step** before any page, post or deck goes out.
- [ ] **A plain facts section for comparing buyers:** setup, rounds covered, where data is stored and which providers process it.

## At launch

- [ ] Narrow "Your data stays with you" on the GitHub profile and the website to what is true: storage on college servers, processing by named providers.
- [ ] Narrow the two outcome claims ("the real room stops being frightening", "you walk in ready") until the pilots supply evidence.
- [ ] In the pilot interviews, ask about the last mock round the placement cell ran, and keep the placement officers' wording.

## Open questions

- Do pilot colleges accept student answers being processed by a hosted model provider? Ask before the charter is signed (see [pilot_charter_before_the_pilot_starts](../go_to_market_and_distribution/pilot_charter_before_the_pilot_starts.md)).
