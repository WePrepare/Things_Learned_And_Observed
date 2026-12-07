# Every comparison claim needs dated evidence and an owner

> **Category:** website › landing_and_marketing_pages · **Matters at:** website build · **Sources:** [S026](../../SOURCES.md#s026) · **Updated:** 2026-12-07

What a comparison page should say is in [honest_comparison_that_says_where_we_dont_fit](honest_comparison_that_says_where_we_dont_fit.md). This note is about keeping it checkable.

## What to learn

- **A buyer should be able to reproduce the comparison** from what the page shows: which products, which plans, which date, and what "yes" means. (S026)
- **A "no" may only mean we didn't find it** in public documents. Say which. (S026)
- **Choose the rows from the buyer's decision,** not from the features we win. (S026)
- **Keep a claim register.** For each cell: the criterion, the product and plan, the evidence with its date, the limits, whether it was documented or tested, an owner, the next review, and any correction. (S026)
- **Hold our own column to the same standard.** (S026)
- **Review on a date and on events:** a price change, a release, a report that we're wrong. Give people a way to tell us. If a claim can't be checked soon, label or remove it. (S026)

## How it applies to WePrepare

**We already publish a comparison:** the table on the public GitHub profile, with 8 rows and 6 columns. Checked 2026-12-07.

What is good:
- There is real evidence behind it: `competitor_review.html`, with 70 source links, read on 14 November 2026.
- The caption is honest. It says others were compared "on what they advertise publicly, not tested hands-on", and that they lead on real users, question-bank size, Hindi and phone apps.

What fails S026's tests:
- **No products are named,** only groups such as "AI interview coaches". A reader can't check any cell.
- **We score "yes" in every row,** because the rows were chosen that way. Users, Hindi and a phone app appear in the caption, not as rows. The pitch deck's version has a "proven with real users" row; the public table doesn't.
- **The rivals we rate highest are mostly missing.** Our review rates products sold to Indian colleges as a high threat: TalkDrill, FloCareer, InCruiter and PlaceReadyAI. Going by the pitch deck's column labels, only TalkDrill is included, under "GD and speaking". These are the products a placement officer will compare us with.
- **"Student data on your college's servers: yes" needs its limit.** Answers and voice are processed by outside providers (see [where_student_data_goes_outside_our_servers](../../security_and_privacy/student_data_protection_and_compliance/where_student_data_goes_outside_our_servers.md)).
- **Nobody owns it.** There is no review date. The review is three weeks old, in a market where one rival shipped two apps that same month.

## Build in from day one

- [ ] A claim register as a data file. The page's table is generated from it, and the build fails on a cell with no evidence, date or owner.
- [ ] The college page compares named products a placement officer would consider, with rows chosen by what they ask, including rows we lose.
- [ ] The page shows when it was last checked and how to report a mistake.

## At launch

- [ ] The GitHub profile's table is corrected, or removed until it can be.

## Keep doing after launch

- [ ] The owner rechecks the register on its review date, and whenever a listed product changes.

## Open questions

- Are we comfortable naming competitors on a public page? If not, let readers fill in the product they are considering against our criteria.
