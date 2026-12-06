# Security and privacy

Keeping accounts, systems and student data safe, and staying within the law.

**Not here:** licences for models and assets → [business_and_legal/](../business_and_legal/). Writing the privacy policy text → [business_and_legal/](../business_and_legal/).

## Subtopics

| Folder | For |
|---|---|
| `authentication_and_sessions/` | Sign-in, tokens, sessions, SSO for colleges |
| `authorization_and_roles/` | What each role (student, placement officer, admin) may see and do |
| `api_hardening/` | CORS, rate limits, input limits, abuse protection |
| `secrets_management/` | API keys, rotation, keeping keys out of the client and the repo |
| `student_data_protection_and_compliance/` | Personal data of students, recordings, consent, India's DPDP Act |
| `dependency_vulnerabilities/` | Vulnerable packages, audits, upgrade policy |

## Notes

### student_data_protection_and_compliance/

| Note | In one line | Matters at |
|---|---|---|
| [five_checks_before_data_is_used_for_a_new_purpose](student_data_protection_and_compliance/five_checks_before_data_is_used_for_a_new_purpose.md) | Origin, freshness, permission, validation, expiry. M04 already keeps consent per purpose and M24 shows colleges only what students share; the gaps are direct students' college field, marketing email, and stale contacts | before deployment |
| [erasure_must_reach_every_module](student_data_protection_and_compliance/erasure_must_reach_every_module.md) | M04 and M01 can delete a student; M06, M13 and M16 show no deletion route, and M04's delete tells no one; one request must reach every module | before deployment |

Related: injection through student documents is in [ai_and_llm/safety_and_guardrails](../ai_and_llm/safety_and_guardrails/indirect_prompt_injection_from_student_documents.md).
