# A timeout is not a failure: check before doing it again

> **Category:** engineering_practice › architecture_and_modularity · **Matters at:** before deployment · **Sources:** [S028](../../SOURCES.md#s028) · **Updated:** 2026-12-07

## What to learn

- **A timeout only says we stopped waiting.** The other side may have finished the work and lost the reply. (S028)
- **Three outcomes, not two:** done, not done, and unknown. Alert on "unknown", not only on "failed". (S028)
- **Repeat only what is safe to repeat.** (S028)

  | Action | After a timeout |
  |---|---|
  | Read something | Usually safe |
  | Set a field to a value | Often safe; check what it triggers |
  | Create a record | Likely to duplicate |
  | Send an email, take a payment | Check first, always |

- **Give each intended action its own key,** and reuse that key on every retry, so the receiver can recognise a repeat. Never use an email address as the key. (S028)
- **A key protects one step, not a chain.** Track each step separately. (S028)

## How it applies to WePrepare

**Our shared outbox is already built on this idea.** Platform_Core's `outbox.py` claims a row before sending, backs off when the other side is down, and keeps stuck rows visible. It delivers at least once, so it depends on every receiver being safe to repeat.

| Receiver | Safe to repeat? |
|---|---|
| M04 Memory | **Yes.** Each observation's id is built from its content, and a repeat returns "duplicate" without moving the skill graph |
| **M13 Evaluation_Engine** | **No. Confirmed by test, 2026-12-07** |

**The bug in M13.** We posted the same answer twice, with the same `turn_id`, on a throwaway database with a stand-in model:
- it was scored both times: 3 model calls, then 3 more, with the three-evaluator setup;
- two evaluations were stored for one answer, and both count as live.

M06's own notes say "a row M13 already has is a no-op there". It isn't.

**When it would happen.**
- M06 waits 60 seconds for a score, then treats the request as "unreachable" and tries again, with no limit on the number of tries.
- M13 waits out the model provider's rate limits while scoring. On the free plan, that can push a score past the 60 seconds.
- Scoring is most of the cost of an interview, so each repeat uses up quota that other students need.

We have not seen it happen in a live run. The skill graph is protected, because M04 ignores the repeat.

**The likely fix is small:** when a turn already has a live evaluation and the request isn't a deliberate re-score (`supersedes`), M13 returns the existing one.

**The same rule will apply to what comes next:** sign-in emails, report emails and student payments.

## Before deployment

- [ ] M13 returns the existing evaluation for a turn it has already scored, with a test that posts the same turn twice.
- [ ] A request that arrives while the first is still being scored waits for it or is refused, rather than scoring in parallel.
- [ ] Every other receiver of the outbox has the same "post it twice" test.

## Before taking payments

- [ ] Every payment and email carries one key per intended action, reused on retries.

## Open questions

- M02's coverage ledger is described as safe to repeat. We have not tested it.
