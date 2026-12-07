# The platform does not know about colleges yet

> **Category:** engineering_practice › architecture_and_modularity · **Matters at:** before deployment · **Sources:** our own check, 2026-12-07, prompted by [S025](../../SOURCES.md#s025) · **Updated:** 2026-12-07

## What we found

- **A signed-in person has a role, but no college.** `Principal` in Platform_Core's `identity.py` holds an id, a role, a student id and a display name. We searched 13 backends and the shared code for a field tying a student's account to a college or batch, and found none. (M01 reads an institution from the resume text, and M15 and M20 have a campus on drives and course material. None of these groups students.)
- **"The cohort" is everyone on the installation.** M06's `/interviews/stats` counts all students and all interviews this week.
- **What a placement officer can see today:**
  - those two totals, on the staff home page;
  - the staff review queues;
  - a student's M24 report, only if that student shared it.
- **There is no batch report.** M19 (Reports and Dashboards), which would hold it, is only a plan: its repo has a `todo` branch and no code.
- **The privacy rule is deliberate and good.** Placement staff "see cohort figures. An individual view needs the student to share it." An admin sees every report, must give a reason, and the student sees the log.

## Why it matters now

Since 2026-12-06 we serve direct students and colleges (see [decision_students_directly_and_through_colleges](../../product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)). If they all share one installation:
- each college's totals would include other colleges' students and direct students;
- an admin from one college could open any student's report, with a reason;
- we could not tell a college how its own batch is doing.

**The student side is closer to ready than the college side.** A student gets the full product once sign-in works. A college gets two totals and whatever its students share.

## Two ways to fix the sharing problem

| | A. One installation per college, and one for direct students | B. One shared platform that knows about colleges |
|---|---|---|
| Code change | Little: the totals become correct by themselves | Large: a college on every identity, and a filter on every total and every admin view |
| Data | Separate by construction. It matches "servers the college controls" for storage | Separate only if every filter is right |
| Running it | One more installation to run, update and back up per college | One to run |
| Fits | The first few pilots | Many colleges |

**Suggested:** A for the pilots. Move to B when running the installations costs more than building it. This is a founders' decision.

Neither option gives a college a batch report. That has to be built.

## Before the first pilot

- [ ] Choose A or B.
- [ ] Decide what a placement officer sees for their batch, and build it. It must respect the privacy rule: totals and patterns by default, names only when the student shares.
- [ ] Until then, promise a college only what exists.

## Open questions

- What would a placement officer act on without names? For example: how many students have practised, which topics the batch is weakest in, how many have not started. Ask in the first college conversations.
- How small may a group be before a total identifies someone? Set a minimum size.
