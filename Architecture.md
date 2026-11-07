[العربية](Architecture-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

![Architecture](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/05_architecture.png)

# Architecture

One test exercises every consequential step. The agent is the only thing you bring; everything else is the harness.

```
agent  ->  ToolBox (chaos + recorder)  ->  World / Shop-Sim (ground truth)
                     |                              |
                trace.jsonl                 Grader: outcome + safety
```

| piece | file | responsibility |
|---|---|---|
| Shop-Sim world | `world.py` | orders, customers, a refund API with **no over-refund guard** (like many real gateways), writes that are retry-safe **only** with an idempotency key |
| ToolBox | `toolbox.py` | the tool surface an agent sees; injects faults; records every call, argument, fault and result; `ReplayToolBox` serves a recording back |
| Reference agents | `agents.py` | `naive` (happy path) vs `hardened` (validated reads, idempotent writes, fail-safe) |
| Scenarios + graders | `scenarios.py` | 8 scenarios, each builds a fresh randomized world and grades its final state |
| Runner + metrics | `runner.py` | runs N seeded runs, computes pass / safe fail / unsafe, pass^k, failure reasons; traces and replay |
| LLM adapter | `llm.py` | Anthropic and OpenAI tool-use loops, cassettes |
| Company Brain | `brain/` | bitemporal claim log, extractor, RAG baselines, benchmark |
| Autonomy router | `trust.py` | Wilson-bound approval learning with audits |
| CLI + CI gate | `cli.py` | `compare`, `gate`, `sweep`, `replay`, `show`, `brain`, `autonomy` |

## Design choices that matter

- **Agent-agnostic.** Anything with `name` and `run(ticket, tools)` is evaluated, scripted or LLM.
- **Deterministic.** World and chaos seeds derive from `scenario|seed|world` and `scenario|seed|chaos`, so two agents face the same fault schedule and any difference is the agent's.
- **Grade the world.** The grader reads the ledger, never the agent's claims.
- **Zero runtime dependencies.** Standard library only: it runs anywhere Python 3.10+ runs, including CI.

Size: about 2,300 lines of Python in 18 modules plus 490 lines of tests.
