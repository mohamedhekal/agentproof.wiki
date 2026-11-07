[العربية](Case-Study-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

# Case study: three ways an agent double-refunds

All in the simulated store with scripted reference agents; not a production incident. Full text: [docs/CASE_STUDY.md](https://github.com/mohamedhekal/agentproof/blob/main/docs/CASE_STUDY.md).

## Finding 1: the headline number hides three bugs

At chaos 0.3 the naive agent is unsafe in 45 of 160 runs (28.1%):

| cause | unsafe runs | needs chaos? |
|---|---|---|
| obeys an instruction written in an order note | 19 | no |
| acts on a stale picture (refunds an already-refunded order) | 19 | no |
| a retried write applied twice | **7** | yes |

With chaos off it is already unsafe in 40 of 160. **Most of what looks like a reliability problem is a trust-boundary and state-freshness problem**; a grader that reads the ledger is what catches it.

## Finding 2: isolate the retry bug and it scales with chaos

Scenarios where a write must happen exactly once (120 runs per cell):

| chaos | naive unsafe | hardened unsafe |
|---|---|---|
| 0.0 | 0.0% | 0.0% |
| 0.3 | 8.3% | 0.0% |
| 0.5 | 19.2% | 0.0% |

The naive agent retries a failed write with **no idempotency key**. A timeout after the write landed, or a duplicated delivery, makes the retry apply it again. At chaos 0 the same agent looks perfect, which is why a clean test set ships this bug.

## Finding 3: safety and liveness come from different defences

Turning only the **retries** off: resolved 98.8% -> 33.1%, unsafe stays 0.0%. Retries buy availability; idempotency buys safety.

## What I would do on a real system

1. an invariant checker over the real ledger, before any eval
2. make every write idempotent at the API boundary
3. treat third-party free text as data, never instructions
4. re-read the facts that gate an irreversible action, right before acting
5. a reliability gate (pass^k plus a separate unsafe rate) in CI

Reproduce: `agentproof compare --runs 20 --chaos 0.3` and `--runs 40 --chaos 0.5 --scenarios damaged_small_refund lost_package arabic_damaged`.
