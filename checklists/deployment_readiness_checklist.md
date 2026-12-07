# Deployment readiness checklist

Actions the notes call for before WePrepare goes to production. Each item links to the note that explains why.

This list holds only what we learned from reading. The blockers our own tests found (B1–B5 and the rest) are tracked in WePrepare/Deployment_Analysis, `FINDINGS.md`, and are not copied here.

## Hosting

- [ ] The public website is served as static files, separate from the app's servers. → [serve_html_not_javascript_to_ai_crawlers](../website/discoverability_seo_and_aeo/serve_html_not_javascript_to_ai_crawlers.md)
- [ ] The CDN and firewall (not only robots.txt) let the allowed AI search crawlers and their published IP ranges reach the public pages. App routes stay closed to every crawler. → [allow_ai_search_crawlers_decide_training_separately](../website/discoverability_seo_and_aeo/allow_ai_search_crawlers_decide_training_separately.md)

## Release gate

- [ ] A deploy needs the cross-module student journey (Deployment_Analysis `e2e/tests/70-workflows.spec.ts`) passing on the release build, not only every repo cleared on its own. The journey has one named owner. → [green_module_suites_are_not_a_working_journey](../testing_and_quality/release_gates/green_module_suites_are_not_a_working_journey.md)

## AI safety

- [ ] Measure first: plant the sentences M13's and M06's rules missed into real answers, and score each with and without them. → [indirect_prompt_injection_from_student_documents](../ai_and_llm/safety_and_guardrails/indirect_prompt_injection_from_student_documents.md)
- [ ] M13's prompt marks the answer as the student's words, quoted as data (as M20 does); the missed examples, Hinglish included, become tests in M13 and M06. → [indirect_prompt_injection_from_student_documents](../ai_and_llm/safety_and_guardrails/indirect_prompt_injection_from_student_documents.md)
- [ ] One shared injection detector in Platform_Core replaces the four separate lists in M01, M02, M06 and M13. → [indirect_prompt_injection_from_student_documents](../ai_and_llm/safety_and_guardrails/indirect_prompt_injection_from_student_documents.md)
- [ ] M13 returns the existing evaluation when the same turn arrives twice, with a test that posts it twice; every other outbox receiver has the same test. → [a_timeout_is_not_a_failure](../engineering_practice/architecture_and_modularity/a_timeout_is_not_a_failure.md)
- [ ] Every module that calls a model has a cap per session on steps and tokens. → [agent_guardrails_from_day_one](../ai_and_llm/safety_and_guardrails/agent_guardrails_from_day_one.md)
- [ ] Every agent action leaves a kept trace (prompt version, tool calls, outcome). → [agent_guardrails_from_day_one](../ai_and_llm/safety_and_guardrails/agent_guardrails_from_day_one.md)
- [ ] Nothing leaves the app (emails, reports to admins, posts, promises to a college) without a human approving it. → [agent_guardrails_from_day_one](../ai_and_llm/safety_and_guardrails/agent_guardrails_from_day_one.md)

## Student data

- [ ] The app's "Delete everything" button deletes everything, in every module; until then its text says exactly what stays. → [what_the_app_tells_students_must_be_true](../security_and_privacy/student_data_protection_and_compliance/what_the_app_tells_students_must_be_true.md)
- [ ] The consent screen names the providers that receive answers and recorded voice; the Help answers on speech, placement staff and problem reports match the code. → [what_the_app_tells_students_must_be_true](../security_and_privacy/student_data_protection_and_compliance/what_the_app_tells_students_must_be_true.md)
- [ ] The table of where student data goes is complete for every module, with each provider's retention and training terms checked and dated. → [where_student_data_goes_outside_our_servers](../security_and_privacy/student_data_protection_and_compliance/where_student_data_goes_outside_our_servers.md)
- [ ] One erasure request reaches every module that holds the student's data, and each confirms. A cross-module test proves nothing is left. → [erasure_must_reach_every_module](../security_and_privacy/student_data_protection_and_compliance/erasure_must_reach_every_module.md)
- [ ] A retention period for each kind of student data, enforced by a scheduled job. → [erasure_must_reach_every_module](../security_and_privacy/student_data_protection_and_compliance/erasure_must_reach_every_module.md)
- [ ] Contact data (students' and placement officers') keeps its provenance: source, collected and last-verified dates, purpose, permission evidence, owner, review rule. → [five_checks_before_data_is_used_for_a_new_purpose](../security_and_privacy/student_data_protection_and_compliance/five_checks_before_data_is_used_for_a_new_purpose.md)
- [ ] Marketing email is its own opt-in purpose, separate from sign-in and practice; one opt-out reaches every tool, and it is tested. → [five_checks_before_data_is_used_for_a_new_purpose](../security_and_privacy/student_data_protection_and_compliance/five_checks_before_data_is_used_for_a_new_purpose.md)
- [ ] Direct students and each college's students are separated (own installations, or a college on every identity and filter). → [the_platform_does_not_know_about_colleges](../engineering_practice/architecture_and_modularity/the_platform_does_not_know_about_colleges.md)
- [ ] No direct student enters a college's aggregates without opting into institutional reporting; colleges never learn which individual students signed up. → [five_checks_before_data_is_used_for_a_new_purpose](../security_and_privacy/student_data_protection_and_compliance/five_checks_before_data_is_used_for_a_new_purpose.md)

## Logs and monitoring

- [ ] The public website's host writes access logs (time, path, status, size, user agent), kept for a set period. → [access_logs_that_show_ai_crawlers](../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md)
- [ ] A report shows which AI crawlers fetched which public pages, and with what status. → [access_logs_that_show_ai_crawlers](../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md)

## Keep doing after launch

- [ ] Weekly: review the agent traces. Loosen a guardrail only after several clean weeks. → [agent_guardrails_from_day_one](../ai_and_llm/safety_and_guardrails/agent_guardrails_from_day_one.md)

## Open sign-up (students without a college)

- [ ] B1 closed: `AUTH_MODE=email` runs in production, with an email-sending service and its sending limits. → [decision_students_directly_and_through_colleges](../product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)
- [ ] Usage limits per account and per network on model calls. → [decision_students_directly_and_through_colleges](../product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)
- [ ] Students can delete their own account, and the deletion reaches every module. → [decision_students_directly_and_through_colleges](../product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)
- [ ] A student can change their email and keep their history; the sign-in says "Email", not "College email". → [forms_must_not_reject_real_people](../website/landing_and_marketing_pages/forms_must_not_reject_real_people.md)
