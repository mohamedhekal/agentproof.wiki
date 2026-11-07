[العربية](Home-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

![AgentProof](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/01_cover.png)

# AgentProof

**Prove trust before production.** A flight simulator for AI agents that take real actions (refund, reship, message customers): it breaks their tools the way production does, checks the *real state of the world* instead of the transcript, records every failure so it can be replayed, and blocks a release when safety regresses. Python, zero runtime dependencies, MIT.

> Everyone is building agents. Almost nobody can say whether an agent will behave on the fiftieth run as it did on the first, when the network, the tools and the inputs turn hostile. AgentProof answers with numbers you can reproduce.

## Watch the 3-minute explainer

[![AgentProof explainer (English, 3 min)](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/video/thumb-en.jpg)](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-EN-final.mp4)

The whole idea and its goal in three minutes: [English video](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-EN-final.mp4) ([subtitles](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-EN.srt)) | [الفيديو بالعربي](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-AR-final.mp4) ([الترجمة](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-AR.srt)). Every number in it comes from this repo and is reproducible.

## Try it now

**[Live demo](https://mohamedhekal.github.io/agentproof/)**: runs in your browser (no install, no server, no API key). Drag the chaos slider, compare a naive and a hardened agent, open a failing run and replay it, and replay a recorded Claude run. *It is a demo to explain the idea: scripted agents on a simulated store, not a benchmark of any model.*

## Start here

| I want to... | Read |
|---|---|
| try it without installing anything | [Live demo](https://mohamedhekal.github.io/agentproof/) |
| understand how it fits together | [Architecture](Architecture) |
| see what is being broken, and why those faults | [Chaos Engine](Chaos-Engine) |
| understand pass / safe fail / unsafe and pass^k | [Grading Model](Grading-Model) |
| debug a failure I cannot reproduce | [Replay and Cassettes](Replay-and-Cassettes) |
| decide when a human must be pulled in | [Calibrated Autonomy](Calibrated-Autonomy) |
| give an agent memory that survives corrections | [Company Brain](Company-Brain) |
| test a real model (Claude / OpenAI) | [LLM Adapter](LLM-Adapter) |
| see which prompt rule carries which guarantee | [Prompt Ablation](Prompt-Ablation) |
| read the three-bugs case study | [Case Study](Case-Study) |
| plug in my own agent and gate my CI | [Bring Your Own Agent](Bring-Your-Own-Agent) |
| know what skills and techniques this shows | [Skills and Tech](Skills-and-Tech) |
| know what it does NOT prove | [FAQ and Limits](FAQ-and-Limits) |

## The numbers (all reproducible)

| result | number |
|---|---|
| naive vs hardened agent, 30% tool-call chaos, 160 runs each | **28.1% vs 0.0%** unsafe; 56.2% vs 98.8% resolved |
| where the naive agent's 28.1% comes from | 19 injected-instruction, 19 stale-state, only **7** retry duplicates |
| Claude (live, recorded), chaos 0.3, 40 runs | 40/40 resolved, 0 unsafe (bounded evidence, see [LLM Adapter](LLM-Adapter)) |
| Claude when the API has no idempotency key | **10.4%** unsafe: it retried a timed-out write blindly 5 of 5 times |
| Company Brain vs RAG + recency, 10 seeds | **99.9% vs 78.4%** (87.0% vs 67.1% when 15% of phrasing is new) |
| calibrated router vs static limit, 4,000 simulated actions | **0.7% vs 13.7%** bad auto-actions |
| tests / runtime dependencies | 48 / 0 |

## The pitch deck

![The problem](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/02_problem.png)
![The solution](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/04_solution.png)

The full 17-slide deck is in the repo: [docs/pitch](https://github.com/mohamedhekal/agentproof/tree/main/docs/pitch). It states its own limits: scripted agents are not LLM benchmarks, the Brain result uses invented messages and rule-based extraction, the autonomy result is a simulation, and the business-model slide is a proposal, not traction.
