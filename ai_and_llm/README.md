# AI and LLMs

The language models behind WePrepare's interviewers, scoring and notes: how to choose, prompt, evaluate and pay for them.

**Not here:** speech and faces → [voice_video_and_realtime/](../voice_video_and_realtime/). Model licences → [business_and_legal/](../business_and_legal/).

## Subtopics

| Folder | For |
|---|---|
| `models_and_providers/` | Which model for which job, provider comparisons, fallbacks |
| `prompting/` | Prompt patterns, system prompts, structured output |
| `evaluation_and_scoring/` | Judging answers with an LLM, rubrics, consistency, bias |
| `cost_tokens_and_rate_limits/` | Token budgets, rate limits, caching, cost per session |
| `safety_and_guardrails/` | Refusals, prompt injection, keeping the interviewer on task |
| `retrieval_and_agents/` | RAG, tool use, multi-step agents |

## Notes

### safety_and_guardrails/

| Note | In one line | Matters at |
|---|---|---|
| [agent_guardrails_from_day_one](safety_and_guardrails/agent_guardrails_from_day_one.md) | Allowlists, caps per session, human approval before anything leaves the app, kept traces, AI labels; fixed workflows before agents | before deployment |
| [indirect_prompt_injection_from_student_documents](safety_and_guardrails/indirect_prompt_injection_from_student_documents.md) | Resumes, JDs, slides and spoken answers are untrusted; M01/M02 defend, the scorer (M13) shows no defence in code; one shared helper in Platform_Core | before deployment |
