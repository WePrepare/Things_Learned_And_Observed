# The integration questions a college will ask, and our honest answers today

> **Category:** product_and_growth › go_to_market_and_distribution · **Matters at:** at launch · **Sources:** [S027](../../SOURCES.md#s027) · **Updated:** 2026-12-07

## What to learn

- **A connector logo proves a connection exists, not that it fits the work.** (S027)
- **Eight questions a careful buyer asks:** (S027)
  1. What kind of connection is it, and who runs it?
  2. Which records and fields move?
  3. In which direction, and who wins a conflict?
  4. How fresh is the data, and at what volume?
  5. What must be in place first: plans, roles, permissions?
  6. Who owns it day to day, and who fixes it?
  7. What are the limits and the ways it fails?
  8. What must a technical person still check?
- **Give one of four answers to each:** supported; supported with a condition; not supported; not yet verified. "Not documented" is not the same as "supported". (S027)
- **Different people care about different things.** The person using it asks whether it fits the work, IT asks about control and permission, and finance asks about total cost. (S027)

## How it applies to WePrepare

We are the vendor here. Our answers today, checked 2026-12-07:

| A college will ask | Answer today |
|---|---|
| Can students use our college login (single sign-on)? | **Not supported.** Sign-in is a code sent to an email address. A comment in the shell mentions college sign-on as planned |
| Can we upload our student list? | **Not supported.** We found no import. Each student signs in alone |
| Does it connect to our learning system or ERP? | **Not supported** |
| Can we export results? | **Not supported for staff.** A student can download their own memory data |
| Which students does the placement officer see? | Two totals for everyone on the installation, plus reports students share (see [the_platform_does_not_know_about_colleges](../../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md)) |
| Where does student data go? | See [where_student_data_goes_outside_our_servers](../../security_and_privacy/student_data_protection_and_compliance/where_student_data_goes_outside_our_servers.md) |
| What must our IT team provide? | **Not yet written down:** supported browsers, microphone access, network rules, and server needs if it runs on the college's machines |
| Who fixes it when it breaks? | **Not yet decided** |

- **For a first pilot, "not supported" is fine if we say it first.** Sixty students can sign in by email. It stops being fine for a whole college.
- **Student list upload is likely the first real need,** because it also gives the placement officer a batch to look at. That is our guess; ask in the first conversations.

## Before the first pilot

- [ ] A one-page "what connects and what doesn't" sheet from this table, with the date it was checked.
- [ ] A short IT requirements page: browsers, microphone, network, servers.
- [ ] A named person, and expected reply time, for problems.

## Open questions

- Which does a college need first: single sign-on, student list upload, or an export?
