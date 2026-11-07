[العربية](Company-Brain-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

![Company Brain](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/11_company_brain.png)

# Company Brain

> Memory that survives corrections.

Agents that run for months need memory that stays *correct* as facts change. Embed-and-retrieve cannot tell a superseded fact from a current one, cannot answer "what did we believe last March?", and cannot say where an answer came from.

## The model: a bitemporal claim log

Every message becomes a **claim** with two time axes: *valid time* (when it is true in the world) and *system time* (when we learned it, and when we stopped believing it). Corrections, retroactive dates ("effective March 1") and retractions ("ignore my last message") rewrite beliefs **without deleting history**. Every answer carries provenance, and same-day disagreements are flagged and resolved by source authority.

```text
$ agentproof brain --explain "Cairo Textiles" terms
  O0172 [finance ] heard 2026-01-26  true from 2026-01-26  claim      '30'  believed
  O0173 [whatsapp] heard 2026-01-26  true from 2026-01-26  claim      '60'  believed  <- conflict, finance outranks whatsapp
  O0309 [finance ] heard 2026-03-19  true from 2026-03-19  claim      '15'  RETRACTED 2026-06-25
  O0532 [finance ] heard 2026-06-25  true from 2026-03-19  correction '30'  believed
current answer: '30'  (from O0532, finance)
```

## Benchmark (invented data)

About 540 messages per seed (WhatsApp / email / CRM / sales / finance; English and Egyptian Arabic; typos; chatter that mentions clients but states nothing), 300 questions per seed (current value, value *as of* a past date, what we *believed* on a past date). Mean of 10 seeds.

| system | all | tricky | provenance | flags conflicts |
|---|---|---|---|---|
| **brain** | **99.9%** | **99.8%** | **99.9%** | recall 100% |
| RAG + recency | 78.4% | 73.4% | 75.5% | never |
| RAG top-1 | 37.3% | 32.4% | 16.6% | never |

"Tricky" = the attribute had a retroactive change, correction, retraction or conflict. The baselines get a date filter and the *same extractor*, so the gap is the architecture.

## The honest part

The extractor is rule-based and tuned to the generator's phrasings, so 99.9% is a ceiling, not a forecast. With `--unseen` a share of messages use phrasing it has never seen:

| unseen phrasing | brain | RAG + recency | RAG top-1 |
|---|---|---|---|
| 0% | 99.9% | 78.4% | 37.3% |
| 15% | 87.0% | 67.1% | 36.0% |
| 30% | 76.3% | 59.7% | 35.7% |

The memory model keeps its lead as extraction degrades. The extractor is one pluggable function (`extract(text, clients)`); in production that is where an LLM goes.
