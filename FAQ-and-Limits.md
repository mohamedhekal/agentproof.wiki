[العربية](FAQ-and-Limits-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

# FAQ and limits

## What does this NOT prove?

- **It does not prove production safety.** It is a simulation with 8 scenarios and one fault model.
- The scripted agents are deterministic policies, and the naive one is a deliberate strawman. They demonstrate the harness, not any model.
- The Claude result is 40 runs with a policy-rich prompt, one live run, sampling not pinned. The ablation is 48 runs per variant. Zero failures in 40 supports a pass rate above ~92%.
- The Company Brain benchmark uses invented messages and a rule-based extractor tuned to the generator; 99.9% is a ceiling. The autonomy result is a simulation with a modeled human.
- The OpenAI path is verified over HTTP against a protocol-checking local server, **not** against api.openai.com.

## Is this a benchmark of models?

No. It is a harness. Point it at a model with `claude:<model>` or `openai:<model>`, record a cassette, and the result is reproducible by anyone, but it is only as meaningful as the scenarios and prompt you give it.

## Why scripted agents at all?

So every number is exactly reproducible, and so the harness can be tested without a key. They are labelled as scripted everywhere.

## Is the data real?

No. All data is synthetic and invented, including the Arabic and English messages.

## How do I reproduce a number?

Every table in this wiki has a command in the repo docs. Models replay offline from committed cassettes: `agentproof compare --agents replay:cassettes/claude.jsonl --runs 5 --chaos 0.3`.

## What is the single biggest takeaway?

Put the guard in the API and the tools, not in the prompt: idempotency keys, hard policy caps, state re-reads. The model is good at engineering hygiene and bad at knowing your company's numbers.
