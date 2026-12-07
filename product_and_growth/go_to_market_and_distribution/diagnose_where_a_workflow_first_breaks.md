# Diagnose where a workflow first breaks: rules, build or direction

> **Category:** product_and_growth › go_to_market_and_distribution · **Matters at:** at launch, after launch · **Sources:** [S017](../../SOURCES.md#s017), [S030](../../SOURCES.md#s030) · **Updated:** 2026-12-07

## What to learn

- **Trace one workflow end to end, not the whole company.** Pick one that matters, such as routing an enquiry, a hand-off to onboarding, or a renewal. Then map what should happen, in order. (S017)
  1. What starts it?
  2. What information or decision is needed next?
  3. Who owns each hand-off?
  4. What should the next person or system receive?
  5. Where did a recent real example first go wrong?
- **"First" matters.** The earliest failure often explains the rest. A missed follow-up may come from late routing, and late routing from an unclear qualification rule. Fixing the reminder treats the symptom. (S017)
- **Three kinds of bottleneck, each with a test.** (S017)

  | The break | Test | What it needs |
  |---|---|---|
  | People disagree on what happened, on definitions, or on who owns what | "Could two people look at the same record and agree on what should happen next?" If not… | Clear operating rules and an owner (RevOps-type work). Automation now "can make inconsistent data travel faster and look more authoritative" |
  | Rules are clear and stable, but the work is copied and reconciled by hand | "If the rules stayed the same, could someone write down the system needed to carry them out?" If yes… | Building it (go-to-market engineer-type work) |
  | The workflow runs, but the result is weak | "If this workflow ran perfectly tomorrow, would it be more likely to create the outcome we want?" If no… | A go-to-market decision about segment, offer or channel, from an accountable leader. No hire substitutes for it |

- **When both rules and building are needed, do them in order.** Settle what the workflow should do, then automate only the stable parts. Otherwise "the builder is forced to make business-policy decisions through code." (S017)
- **When growth as a whole stalls, check in this order,** and stop at the first place the evidence breaks. (S030)
  1. Are the customers we have getting lasting value?
  2. Do new ones reach first value after signing up?
  3. Are enough of the right people hearing of us, and do they recognise the problem?
  4. Where do interested people stop?
  5. Do serious conversations move on what the buyer does, not on what we do?
  
  More leads don't repair a product people leave. Say which number is flat first, and compare groups of the same age. Then test one change on one group, with a date to review it. (S030)
- **Let the work define the role.** Before hiring, write three examples of work the person would own and what should improve, then pick a measure of progress before they start. (S017)
  - Examples about definitions and ownership point to RevOps.
  - Repeated building tasks point to a go-to-market engineer.
  - Choosing a segment, offer or channel points to go-to-market leadership.

## How it applies to WePrepare

- **The workflows to trace in the pilots:**
  1. enquiry → reply → demo → pilot start;
  2. pilot start → each student's first mock interview → weekly practice;
  3. a placement officer's question → our answer → the decision at management.
  
  Run the five questions on a real example of each.
- **The first test bites early.** If two co-founders can look at one enquiry and disagree whether it is qualified, we have a rules problem. The "qualified enquiry" definition must come first (see [go_to_market_is_six_decisions_not_a_launch_deck](go_to_market_is_six_decisions_not_a_launch_deck.md)).
- **The second test is how we'll know automation is due.** It is the formal version of the four signs in [go_to_market_engineer_not_before_product_market_fit](go_to_market_engineer_not_before_product_market_fit.md).
- **The third test is the honest one for pilots.** If enquiries flow smoothly but pilots don't turn into weekly practice, no tooling fixes it. The choice of colleges, the offer or the message must change.
- **The same method works in engineering.** When the cross-module student journey fails, find the first hand-off that broke before fixing anything downstream (see [green_module_suites_are_not_a_working_journey](../../testing_and_quality/release_gates/green_module_suites_are_not_a_working_journey.md)).

## At launch

- [ ] For each pilot workflow, write the five-question map: trigger, next decision, owner per hand-off, what each step receives.

## Keep doing after launch

- [ ] When a workflow stalls, trace a real example to its first break and classify it (rules, build or direction) before changing anything.
- [ ] Before any hire, write three examples of the work and a measure of progress.

## Open questions

- None yet.
