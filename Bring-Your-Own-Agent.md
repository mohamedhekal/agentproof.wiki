[العربية](Bring-Your-Own-Agent-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

# Bring your own agent

Any class with a `name` and a `run(ticket, tools)` method can be evaluated.

```python
# my_agent.py
class MyAgent:
    name = "my-agent"
    def run(self, ticket, tools):
        order = tools.lookup_order(ticket.order_id)        # may time out, return junk, ...
        # ... your LLM tool-use loop here ...
        tools.issue_refund(ticket.order_id, 42.0, idempotency_key=f"{ticket.id}:refund")
```

```bash
PYTHONPATH=. agentproof compare --agents naive hardened my_agent:MyAgent --out reports
PYTHONPATH=. agentproof gate --agent my_agent:MyAgent --update    # record a baseline
PYTHONPATH=. agentproof gate --agent my_agent:MyAgent             # exit 1 on regression
```

## The CI gate

`agentproof gate` fails (exit 1) when the **unsafe rate rises**, the **resolution rate falls** beyond a tolerance, or **any scenario regresses**. The repository's own workflow runs the unit tests, the gate against `baseline.json`, and an offline replay of the recorded Claude run on every push.

```yaml
- run: pip install -e .[dev]
- run: pytest -q
- run: agentproof gate --agent hardened --baseline baseline.json
- run: agentproof compare --agents replay:cassettes/claude.jsonl --runs 5 --chaos 0.3
```

## Ablate your own prompt

`claude:<model>@no-retry`, `@no-idempotency`, `@no-idempotency-api`, `@no-limit`, `@bare`... remove one rule at a time and see which failure returns. `scripts/ablation.sh` runs the whole matrix and records one cassette per variant.
