# Agent guardrails from day one: allowlists, caps, human approval, traces, labels

> **Category:** ai_and_llm › safety_and_guardrails · **Matters at:** before deployment · **Sources:** [S008](../../SOURCES.md#s008) · **Updated:** 2026-12-06

## What to learn

- **Four kinds of AI are often mixed up.** (S008)

  | Kind | What it does | Example |
  |---|---|---|
  | Generative | Creates content | Draft an email |
  | Predictive | Forecasts | Churn risk |
  | Automation | Follows fixed rules | If X, send Y |
  | Agentic | Reasons, decides and acts with tools | Build a segment, start a journey, answer an enquiry |

- **Use a fixed workflow for predictable work, and add an agent only when flexibility is worth the extra latency and cost.** S008 cites this as Anthropic's rule (*Building Effective Agents*, Dec 2024). (S008)
- **An agent has four parts.** (S008)
  1. A goal, set in words.
  2. Tools it may touch, each exposed as a governed tool.
  3. Memory kept in our database, with retention and deletion wired, "never in the model alone".
  4. Guardrails we enforce.
- **The guardrails, from day one:** (S008)
  - only allowlisted tools and data;
  - caps on steps and on spend;
  - human approval before anything external, such as sending, publishing, refunding or promising a price;
  - a full trace log, reviewed weekly;
  - AI output labelled as AI;
  - retention and deletion of what the agent remembers.
  
  "Treat autonomy as a budget, not a vibe."
- **The test of a real agent:** it writes back to the system of record, shows its trace, and stops on command. Otherwise "it is a chatbot with better copy." (S008)
- **Automate the inside work first:** research, drafting, routing, pausing. Keep a human on sending and spending until the traces have been clean for some weeks. (S008)
- **Expand only when three things improve together:** task success, the quality of the agent's path, and the business number. If they don't, simplify to a fixed workflow before adding autonomy. (S008)
- **Agent projects usually fail for three reasons:** unclear value, uncontrolled cost and no risk controls. (S008)

## How it applies to WePrepare

- **Our product is made of agents, not only our marketing.** These guardrails apply to every one of them:
  - the interview panel (M06);
  - the scorer (M13);
  - the counselor (M16);
  - Rovix (M21);
  - goal follow-up (M22).
- **Spend caps protect other students.** Our model provider's token quotas are shared across all sessions. One runaway loop can use up the quota other students' interviews need, so a cap per session is a fairness rule, not only a cost rule.
- **Open sign-up raises the stakes.** Since 2026-12-06 anyone with an email address can become a student ([decision_students_directly_and_through_colleges](../../product_and_growth/go_to_market_and_distribution/decision_students_directly_and_through_colleges.md)). Caps per account and per network keep fake or runaway accounts from using up everyone's quota.
- **Traces need logs, and we have none.** No backend writes a log file yet (Deployment_Analysis H5). See [access_logs_that_show_ai_crawlers](../../deployment/observability_logs_and_metrics/access_logs_that_show_ai_crawlers.md).
- **Memory with deletion wired is not true across modules yet.** See [erasure_must_reach_every_module](../../security_and_privacy/student_data_protection_and_compliance/erasure_must_reach_every_module.md).
- **Label what is AI.** Our interviewers' faces and voices are generated, and the candidate in our demo videos is a generated face. Marketing material that shows them should say so.
- **Untrusted input is the sharpest risk for an agent that reads student documents.** See [indirect_prompt_injection_from_student_documents](indirect_prompt_injection_from_student_documents.md).

## Build in from day one

- [ ] **Every module that calls a model has a cap per session** on steps and tokens, and a clear failure when the cap is hit.
- [ ] **Every agent action leaves a trace** we keep: prompt version, tool calls, and outcome.
- [ ] **Nothing leaves the app without a human approving it.** That covers emails, reports sent to admins, public posts and anything promised to a college. Keep this until the traces are clean.
- [ ] **Generated faces and voices are labelled as AI** in demos, videos and screenshots used outward.

## Keep doing after launch

- [ ] Review the agent traces weekly. Loosen a guardrail only after several clean weeks.

## Open questions

- Where does a WePrepare agent act outside the app (send, publish, promise) today? List each place, with who approves it.
- Which of our agent flows would be better as fixed workflows?
