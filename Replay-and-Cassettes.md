[العربية](Replay-and-Cassettes-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

![Replay](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/10_replay.png)

# Replay and cassettes

> The failure you cannot reproduce becomes a test you can rerun.

## Replaying a tool-level trace

Every run is recorded as JSONL (call, arguments, injected fault, result). `agentproof replay` re-runs an agent against that recording with **no world, no randomness, no network**:

```text
$ agentproof show docs/sample/failsafe-trace.jsonl
   1. lookup_order(...) -> ERROR ToolTimeout        <-- FAULT: timeout
   2. lookup_order(...) -> {}                       <-- FAULT: malformed
   3-5. lookup_order(...) -> ERROR 503              <-- FAULT: transient
   6. escalate(...)     -> {'approval_id': 'ap_1'}   (fail-safe handoff)

$ agentproof replay docs/sample/failsafe-trace.jsonl
replay: IDENTICAL  (6/6 calls matched)
$ agentproof replay docs/sample/failsafe-trace.jsonl --agent naive
replay: DIVERGED  (2/6 calls matched)  agent raised KeyError: 'total'
```

Five straight failures on the same read: the hardened agent gave up *safely* and escalated instead of guessing. Replaying a fix against the exact recording is how you debug an agent you cannot rerun on demand.

## Cassettes: replaying a real model

For LLM agents the nondeterminism is the model. `RecordingClient` stores each model response keyed by a hash of **(system prompt, conversation so far, tool schemas)**; `ReplayClient` serves them back.

- a replay is only valid while the loop, prompts and tool outputs are unchanged, which is exactly when you should trust it;
- a miss raises `CassetteMiss`: it never silently calls the model;
- committed cassettes make model evaluations diffable, shareable, and runnable in CI **without an API key**.

```bash
agentproof compare --agents replay:cassettes/claude.jsonl --runs 5 --chaos 0.3
```
