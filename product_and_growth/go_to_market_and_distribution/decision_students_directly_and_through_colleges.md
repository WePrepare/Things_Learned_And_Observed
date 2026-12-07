# Decision: students sign up directly, and colleges buy for their students

> **Category:** product_and_growth › go_to_market_and_distribution · **Matters at:** website build, before deployment · **Sources:** a founders' decision, 2026-12-06 (not an article) · **Updated:** 2026-12-07

## The decision

WePrepare serves two customers.
- **Students (B2C):** a student signs up alone and starts practising, without waiting for their college.
- **Colleges (B2B):** a placement cell rolls WePrepare out to a batch of students. Today the placement officer sees only two totals and the reports students share; a batch view has to be built ([the_platform_does_not_know_about_colleges](../../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md)).

Until this decision, the notes assumed students could only come through their college.

## What we already have

Checked 2026-12-06:
- **Self-serve sign-in is designed.** Platform_Shell's `server/auth.ts`, in `AUTH_MODE=email`, emails a six-digit code and sets a signed cookie. Anyone who proves an email address becomes a student; staff roles come only from a configured list.
- **Students can already invite each other.** The student Home page has an "Invite a friend to practise" button (`src/pages/Home.tsx`) that shares the site link.
- **Three things stop it working today:**
  - the sign-in runs only in the development server (Deployment_Analysis B1);
  - no email-sending service is configured (`auth.ts`: "a real pilot needs one");
  - the default mode is still the demo sign-in.

## What it changes in the other notes

| Area | Before | Now |
|---|---|---|
| Ideal customer | One of placement officer or student, undecided | Both. Each has its own profile, still a hypothesis |
| How we sell | Sales-led through colleges only | Product-led for students; sales-led for colleges |
| Messaging | Who the one-liner speaks to, undecided | A student entry page and a college entry page. Each leads with one audience, as S005 advises |
| Role pages | "Start practising" was not possible | A role page can end with "start a practice interview for this role" |
| Demo video | Spoke only to students, the wrong audience | Right for the student page; the college page still needs written sections |
| First value | Every college assisted | Direct students self-serve: their clock starts at sign-up |
| The one number | Pilot colleges' students practising weekly | Students practising every week, reported for direct students and college batches separately |
| The data claim | "Runs on servers the college controls" | Direct students' data is on our servers, so that claim can never be made to them |

## What must be true before students can sign up on their own

1. **B1 is closed.** A production server runs the sign-in, in `AUTH_MODE=email`.
2. **An email-sending service is set up for sign-in codes,** with its own sending limits.
3. **Usage limits per account and per network.** Open sign-up means anyone with an email address spends our model quota. The free plan covers about 3–4 fifteen-minute interviews a day in total (`deployment_&_expected_cost.md`), so open sign-up is impossible on it.
4. **Someone pays for each student's model calls:** our paid account, a limited free tier, or students' own keys (an option the 15K deployment scenario considered). A team decision.
5. **Student pricing is decided and shown.** A student signing up alone can't "write to the founders". They need to see what they get free and what, if anything, they pay. This collides with the no-prices rule of 2026-12-02, which was written with colleges in mind. A team decision.
6. **Terms and consent for individuals.** A direct student isn't covered by a college's agreement. Sign-up shows the terms, what is collected, and which model providers process answers, and asks for consent.
7. **Age.** Our caution, to check during the privacy work: India's data protection law (the DPDP Act) treats under-18s as children, who need a parent's verifiable consent. Anyone can sign up, so the sign-up needs an age confirmation.
8. **Students can delete their own account,** in every module. There is no college to ask on their behalf (see [erasure_must_reach_every_module](../../security_and_privacy/student_data_protection_and_compliance/erasure_must_reach_every_module.md)).
9. **The sign-in welcomes a personal email.** It is labelled "College email" today, and a student can't change their address later ([forms_must_not_reject_real_people](../../website/landing_and_marketing_pages/forms_must_not_reject_real_people.md)).
10. **The free limit is costed,** with its break-even ([show_the_assumptions_behind_any_cost_or_return](../../business_and_legal/pricing_and_packaging/show_the_assumptions_behind_any_cost_or_return.md)).

## What else changes

- **Direct students compare us with free AI mock tools they already use.** Our competitor review rates that group a high threat. The student page must show what those tools don't: a panel that follows up and interrupts, feedback that quotes the student's own words, and one memory across every round.
- **The two channels can feed each other.** Our idea, to test: several direct sign-ups from one college are a reason to talk to its placement officer. For that, sign-up can ask, optionally, for the student's college and graduation year. That is a new purpose: say so at sign-up, never tell a college which students signed up, and keep direct students out of college reports unless they opt in (see [five_checks_before_data_is_used_for_a_new_purpose](../../security_and_privacy/student_data_protection_and_compliance/five_checks_before_data_is_used_for_a_new_purpose.md)).

## Build in from day one

- [ ] **Separate entry pages for students and for colleges,** each opening with its own audience's situation.
- [ ] **Sign-up asks, optionally and with the reason given, for the student's college and graduation year.** It is used only as stated; colleges never see which students signed up.

## Before open sign-up

- [ ] B1 closed: `AUTH_MODE=email` in production, with an email-sending service and its limits.
- [ ] Usage limits per account and per network, and a model plan that covers open sign-up.
- [ ] Student pricing decided, and how it is shown alongside the no-prices rule.
- [ ] Terms, privacy notice and consent at sign-up, naming the model providers, with an age confirmation.
- [ ] Self-service account deletion that reaches every module.

## Open questions

- What does a direct student get free, and what do they pay for?
- Does the no-prices rule now apply to colleges only?
- Who pays for each direct student's model calls?
