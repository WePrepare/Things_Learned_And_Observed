# Five checks before data is used for outreach or any new purpose

> **Category:** security_and_privacy › student_data_protection_and_compliance · **Matters at:** before deployment · **Sources:** [S025](../../SOURCES.md#s025) · **Updated:** 2026-12-07

## What to learn

- **Collecting data ourselves doesn't make it current, accurate or fit for every use.** A record can be historically true and wrong for today. "Attended the webinar on 12 March" stays true; "works at Company X" may not. (S025)
- **Run five checks before using a record.** (S025)

  | Check | Ask | Make it routine |
  |---|---|---|
  | 1. Origin | Where did this field come from, and how? | Keep the source, the collection event and the date. Mark whether the person supplied it, it was observed, imported or inferred |
  | 2. Freshness | Is it current enough for this decision? | Keep "collected at" and "last verified at" separately. Set review windows per field and per use, not one blanket rule. Unknown is a label, not a guess |
  | 3. Permission and purpose | Does the evidence support this use, audience and channel? | Store the notice or consent, its date and source, and any opt-out. A form fill is not broad marketing permission |
  | 4. Validation | Does the value make sense and match its source of truth? | Check formats, duplicates, allowed values and identity matches. Keep verified, self-reported and inferred apart |
  | 5. Correction and expiry | What happens when the person corrects it or opts out, or it stops being useful? | Give it an owner and an expiry rule. Test that corrections and opt-outs reach every downstream tool |

- **Permission is a separate check from quality.** Say why the data is used, and assess any new purpose before reusing it. Rules differ by channel. The article cites UK law; ours is India's DPDP Act. It is "an operating checklist, not legal advice". (S025)
- **Provenance travels with the field:** the value and its source, its dates, the purpose it supports, the permission evidence, its validation state, an owner and a review rule. A label like "CRM contact" says where a record sits now, not where its values came from. Collect only what the use needs. (S025)
- **Test the handoff.** A correction or opt-out must reach every tool that holds a copy, not just the form where it was made. Time how long that takes. (S025)
- **Measure fitness for use, not a "clean database" score.** (S025)
  - the share of records with a traceable source and date;
  - the share of fields within their freshness rule;
  - the share with documented permission for the planned use;
  - validation failures and duplicates;
  - the time it takes an opt-out to reach every tool.
- **If the team can't answer the five checks for a list, pause.** (S025)

## How it applies to WePrepare

**Inside the product, the foundation is good.** Checked 2026-12-06:
- **M04 Memory records consent per purpose:** `practice`, `institutional_reporting` and `research` (`models.py`). Each consent has a grant date, a revocation date and a policy version. Withdrawn data is due for purge within 30 days. No observation is written without an active consent, and withdrawing one purpose leaves the others intact.
- **M24 limits what placement officers see** (`access.py`, decided 2026-12-03). They see a student's individual report only if the student shared it; otherwise only aggregates. Every read by anyone other than the student is logged where the student can see it.

**The gaps are around it, and the B2C decision makes them urgent** (see [decision_students_directly_and_through_colleges](../../product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)):
1. **The direct student's optional college is a new purpose.** The decision note suggests asking for it at sign-up, so that several sign-ups from one college can prompt a talk with its placement officer. That use must be stated at sign-up. Our suggestions:
   - never tell a college which individual students signed up;
   - give at most a count, and only above a minimum size, so no one can be identified.
2. **Direct students must not land in a college's reports by default.** A student who signed up alone hasn't agreed to institutional reporting. They should appear in their college's aggregates only after opting into that purpose. Checked 2026-12-07: no batch is defined at all. Every total counts everyone on the installation, so on a shared one direct students are already in every college's numbers ([the_platform_does_not_know_about_colleges](../../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md)).
3. **Marketing email is a purpose of its own.** It is different from the sign-in code and from practice. It needs its own opt-in, and one opt-out that reaches every tool. M04's skill graph is the wrong place to store marketing permission; decide where contact permissions live.
4. **Placement officers' contact details go stale.** They change roles and colleges. Each record in the enquiry log needs a "last verified" date, and an enquiry is not consent to a newsletter.
5. **Student lists from pilot colleges are imported data.** Each student still consents for themselves at their first sign-in. M04's consent gate already enforces that for the skill graph.
6. **The same logic applies inside the product.** A target role or resume set months ago may no longer be the student's goal. Ask the student to confirm before building a new plan on it.

## Build in from day one

- [ ] **Contact data keeps its provenance:** source, collected and last-verified dates, purpose, permission evidence, owner and review rule. That covers both students' and placement officers' contacts.
- [ ] **Marketing email is its own opt-in purpose,** separate from sign-in and practice. One opt-out reaches every tool, and we test it.
- [ ] **A direct student's optional college is used only as stated at sign-up.** Colleges never learn which individual students signed up. No direct student enters a college's aggregates without opting into institutional reporting.

## Before any outreach

- [ ] Run the five checks on the list. If origin, freshness or permission can't be shown, pause.

## Keep doing after launch

- [ ] Re-verify placement officers' contact details before each outreach season.
- [ ] Measure how long an opt-out takes to reach every tool.

## Open questions

- Where do contact permissions live, given they don't belong in M04?
- One installation per college, or one platform that knows about colleges? See [the_platform_does_not_know_about_colleges](../../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md).
- What does India's DPDP Act require of the notice and consent for each purpose? Settle it in the privacy policy work.
