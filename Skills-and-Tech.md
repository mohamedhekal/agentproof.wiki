[العربية](Skills-and-Tech-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

# Skills and tech

What this project demonstrates, with the file or result that proves it.

| skill | evidence |
|---|---|
| **Reliability engineering for agents** (idempotency, bounded retries, validation, fail-safe handoff) | `agents.py`; the hardened agent holds 0.0% unsafe at every chaos level up to 0.5 |
| **Chaos / fault-injection design** (ambiguous writes, duplicate delivery, malformed payloads) | `toolbox.py`, the [fault table](Chaos-Engine) |
| **Evaluation design** (state-based grading, safety vs outcome, pass^k, seeded determinism) | `scenarios.py`, `runner.py`, [Grading Model](Grading-Model) |
| **Root-cause analysis** (decomposing a headline number into its real causes) | [Case Study](Case-Study): 28.1% = 19 + 19 + 7 |
| **Experiment design / ablation** (one-variable changes; catching that a tool schema leaked the rule and fixing the experiment) | [Prompt Ablation](Prompt-Ablation) |
| **LLM integration** (Anthropic + OpenAI wire formats, parallel tool calls, backoff, record/replay) | `llm.py`, `tests/test_openai_http.py` |
| **Reproducibility** (content-hashed cassettes, replayable traces, seeds) | `cassettes/`, CI replays a real model offline |
| **Data modeling** (bitemporal claims, provenance, conflict resolution) | `brain/`, [Company Brain](Company-Brain) |
| **Applied statistics** (Wilson lower bound, drift fallback, rule-of-three caveats) | `trust.py`, the limits sections |
| **Security thinking** (prompt injection, trust boundaries, untrusted text = data) | `prompt_injection_in_order_note`, `wrong_recipient` |
| **Testing craft** (48 tests incl. a protocol-checking fake HTTP server) | `tests/` |
| **CI/CD quality gates** | `.github/workflows/ci.yml`, `agentproof gate` |
| **Honest technical communication** (claims paired with their limits) | every `docs/` page, [FAQ and Limits](FAQ-and-Limits) |

## Stack

Python 3.10+ (standard library only at runtime), pytest, GitHub Actions, Anthropic Messages API, OpenAI Chat Completions, JSONL traces, SVG charts generated without dependencies. About 2,300 lines of source in 18 modules and 490 lines of tests.

## The role this maps to

Agents in production, evals people actually use to decide what ships, memory that holds months of context on messy operational data, approvals that pull a human in at the right moment: each is a module here with a number next to it and a stated limit.
