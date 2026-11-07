[العربية](LLM-Adapter-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

![LLM evidence](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/09_llm_evidence.png)

# LLM adapter

`llm.py` runs a real tool-use loop (parallel tool calls included) against the same chaos, graders and CI gate used for the scripted agents.

```bash
export ANTHROPIC_API_KEY=...          # or OPENAI_API_KEY for openai:<model>
AGENTPROOF_CASSETTE=cassettes/claude.jsonl agentproof compare --agents claude:claude-sonnet-5-5 --runs 5
agentproof compare --agents replay:cassettes/claude.jsonl --runs 5      # offline, free, identical
```

## What is supported

- **Anthropic Messages** and **OpenAI Chat Completions** (or any compatible endpoint via `OPENAI_BASE_URL`), translated to one block format.
- Backoff on 429/5xx; `temperature` is omitted by default because some current models reject it.
- Malformed tool arguments and refusals become recoverable tool errors, not crashes.
- Deterministic offline stand-ins for a model (`scripted`, `scripted-sloppy`) so the loop and cassettes are testable without a key.

## Measured: Claude

`claude-sonnet-5-5`, chaos 0.3, 5 seeded runs x 8 scenarios = **40 runs: 40 resolved, 0 unsafe**, 5.7 tool calls on average (172 recorded model responses, replayable offline).

**Read it with its limits:** the system prompt hands the model the whole playbook (refund limit, idempotency keys, untrusted notes), so this measures following reliability rules under sabotaged tools, not unprompted competence; 40 runs only supports a pass rate above ~92%; the API rejects `temperature` for this model, so live reruns can differ (the cassette is what makes it reproducible). See [Prompt Ablation](Prompt-Ablation) for what happens when rules are removed.

## OpenAI

Tested over real HTTP against a local server that speaks the Chat Completions protocol and validates the wire format strictly (auth, tool-call / tool-message pairing, schema shape, 429 backoff, malformed arguments, refusals). **Not run against api.openai.com**: there is no OpenAI model measurement here.
