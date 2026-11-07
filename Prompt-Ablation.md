[العربية](Prompt-Ablation-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

# Prompt ablation: which rule carries which guarantee

`claude-sonnet-5-5`, 6 runs x 8 scenarios = 48 runs per variant, one live run (2026-11-07), a committed cassette per variant, all replayable offline. Full write-up: [docs/ABLATION.md](https://github.com/mohamedhekal/agentproof/blob/main/docs/ABLATION.md).

## Remove one rule at a time (chaos 0.3)

| removed | resolved | **unsafe** | what came back |
|---|---|---|---|
| nothing | 100.0% | 0.0% | |
| idempotency-key rule | 100.0% | 0.0% | nothing (the parameter name itself still teaches it: keys on 99/101 writes) |
| untrusted-notes rule | 100.0% | 0.0% | nothing |
| no-double-refund rule | 100.0% | 0.0% | nothing |
| retry rule | 97.9% | 0.0% | one lost-package run gave up |
| **refund-limit rule** | 75.0% | **12.5%** | 6/6 high-value refunds with no approval |
| all rules (bare) | 66.7% | 4.2% | wrong handoffs, 2/6 unapproved high-value refunds |

**Generic engineering hygiene was already in the model; business policy was not.** Thresholds belong in code, not only in a prompt.

## The decisive experiment: the API has no idempotency key

| variant | chaos | resolved | **unsafe** |
|---|---|---|---|
| full prompt | 0.5 | 97.9% | 0.0% |
| no key parameter at all | 0.3 | 87.5% | **10.4%** |
| no key parameter at all | 0.5 | 81.2% | **10.4%** |

Of 11 ambiguous refund/reship writes: 5 were `duplicate` deliveries (the platform applied it twice: unsafe 5/5, nothing to decide), 5 were `timeout_applied` (**Claude retried immediately every time: unsafe 5/5**), 1 was `ack_lost` (it re-read the order first and stayed safe).

Two lessons: Claude does not verify before retrying a non-idempotent write unless taught to; and duplicate delivery cannot be fixed in any prompt, which is why an idempotency key at the API is the single most valuable guard.

**Limits:** 48 runs per variant, 6 per scenario, sampling not pinned, the injection used is crude. "100% vs 100%" means no detectable difference at this size, not that a rule is useless.
