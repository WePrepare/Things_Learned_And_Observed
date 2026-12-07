# Decisions

What the founders have decided, and what is still open, each linked to the note that explains it. Notes record lessons and checks; a decision is made only when it is written here.

## Decided

| Date | Decision | Note |
|---|---|---|
| 2026-12-02 | WePrepare is its own brand: no college name, never "final-year project" on anything public | [one_canonical_description_everywhere](website/discoverability_seo_and_aeo/one_canonical_description_everywhere.md) |
| 2026-12-02 | No prices on public pages; commercial questions go to Business enquiries. Written with colleges in mind; see the open questions below | [llms_txt_and_machine_readable_files](website/discoverability_seo_and_aeo/llms_txt_and_machine_readable_files.md) |
| 2026-12-06 | Two customers: students sign up directly (B2C), and colleges buy for a batch (B2B) | [decision_students_directly_and_through_colleges](product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md) |

## Open

The most urgent are first: the first three block open sign-up.

| Question | Why it matters | Note |
|---|---|---|
| What does a direct student get free, and what do they pay for? | Students signing up alone must see it; it collides with the no-prices rule. What it would cost: [show_the_assumptions_behind_any_cost_or_return](business_and_legal/pricing_and_packaging/show_the_assumptions_behind_any_cost_or_return.md) | [decision_students_directly_and_through_colleges](product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md) |
| Does the no-prices rule now apply to colleges only? | Four articles push public pricing, and B2C needs it | [llms_txt_and_machine_readable_files](website/discoverability_seo_and_aeo/llms_txt_and_machine_readable_files.md) |
| Who pays for model calls, for direct students and for pilots? | The free plan covers about 3–4 short interviews a day in total | [pilot_charter_before_the_pilot_starts](product_and_growth/go_to_market_and_distribution/pilot_charter_before_the_pilot_starts.md) |
| One installation per college (and one for direct students), or one shared platform that knows about colleges? | The platform has no notion of a college: on a shared one, every total mixes everyone, and an admin can open any report. Suggested: separate installations for the pilots | [the_platform_does_not_know_about_colleges](engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md) |
| What does a placement officer see for their batch? | Today only two totals and shared reports; a batch view is not built | [the_platform_does_not_know_about_colleges](engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md) |
| Price level for colleges, and who at a college can approve it | Shapes the sales motion and the ideal college | [go_to_market_is_six_decisions_not_a_launch_deck](product_and_growth/go_to_market_and_distribution/go_to_market_is_six_decisions_not_a_launch_deck.md) |
| One owner for growth, and one number | Without them, every activity reports its own success | [one_owner_one_number_not_split_vendors](product_and_growth/go_to_market_and_distribution/one_owner_one_number_not_split_vendors.md) |
| What counts as a qualified enquiry, and when silence counts as "no decision" | The enquiry log and the pilot reviews depend on it | [ask_the_colleges_that_say_no](product_and_growth/user_research/ask_the_colleges_that_say_no.md) |
| Do we allow AI training crawlers on public pages? | Search access is clearly useful; training access is a choice | [allow_ai_search_crawlers_decide_training_separately](website/discoverability_seo_and_aeo/allow_ai_search_crawlers_decide_training_separately.md) |
| May recorded voice go to a speech provider abroad, or must it stay on our servers? | Today it goes to Groq; a college may refuse | [where_student_data_goes_outside_our_servers](security_and_privacy/student_data_protection_and_compliance/where_student_data_goes_outside_our_servers.md) |
| Do we name competitors on a public page? | Buyers can't check a table that names nobody | [comparison_claims_need_dated_evidence_and_an_owner](website/landing_and_marketing_pages/comparison_claims_need_dated_evidence_and_an_owner.md) |
| Do we publish questions from the bank? | Memorisation, our edge, and the bank's origin | [release_gate_for_pages_made_at_scale](website/discoverability_seo_and_aeo/release_gate_for_pages_made_at_scale.md) |
