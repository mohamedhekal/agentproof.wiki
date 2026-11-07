[English](Architecture) | [الرئيسية](Home-AR) | [الريبو](https://github.com/mohamedhekal/agentproof)

<div dir="rtl">

![المعمارية](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/05_architecture.png)

# المعمارية

اختبار واحد بيمرّ على كل خطوة مؤثرة. الـ agent هو الحاجة الوحيدة اللي بتجيبها إنت؛ الباقي كله الـ harness.

</div>

```
agent  ->  ToolBox (chaos + recorder)  ->  World / Shop-Sim (ground truth)
                     |                              |
                trace.jsonl                 Grader: outcome + safety
```

<div dir="rtl">

| الجزء | الملف | بيعمل إيه |
|---|---|---|
| عالم Shop-Sim | `world.py` | طلبات وعملاء وـ refund API **من غير حماية من الاسترجاع الزايد** (زي gateways حقيقية كتير)، والـ writes آمنة للإعادة **بس** مع idempotency key |
| ToolBox | `toolbox.py` | سطح الـ tools اللي الـ agent بيشوفه؛ بيحقن الأعطال؛ وبيسجّل كل استدعاء وعطل ونتيجة؛ و`ReplayToolBox` بيرجّع التسجيل |
| الـ agents المرجعية | `agents.py` | `naive` (المسار السعيد) مقابل `hardened` (قراءات متحقَّق منها، writes idempotent، fail-safe) |
| السيناريوهات والـ graders | `scenarios.py` | 8 سيناريوهات، كل واحد بيبني عالم عشوائي جديد وبيقيّم حالته النهائية |
| الـ Runner والمقاييس | `runner.py` | تشغيلات seeded، pass / safe fail / unsafe، وpass^k وأسباب الفشل، والـ traces والـ replay |
| محوّل الـ LLM | `llm.py` | حلقات tool-use لـ Anthropic وOpenAI، والـ cassettes |
| Company Brain | `brain/` | سجل claims bitemporal، extractor، baselines للـ RAG، وbenchmark |
| راوتر الاستقلالية | `trust.py` | تعلّم الموافقة بحد Wilson مع audits |
| CLI والـ CI gate | `cli.py` | `compare` و`gate` و`sweep` و`replay` و`show` و`brain` و`autonomy` |

## قرارات تصميم مهمة

- **مش مربوط بنوع agent.** أي حاجة فيها `name` و`run(ticket, tools)` بتتقيّم، مكتوبة أو LLM.
- **حتمي.** seeds العالم والـ chaos مشتقة من `scenario|seed|world` و`scenario|seed|chaos`، فأي agentين بيواجهوا نفس جدول الأعطال والفرق بينهم من الـ agent نفسه.
- **قيّم العالم.** الـ grader بيقرا الـ ledger، مش ادعاءات الـ agent.
- **صفر dependencies في الـ runtime.** standard library بس: بيشتغل في أي مكان فيه Python 3.10+ بما فيها الـ CI.

الحجم: حوالي 2,300 سطر Python في 18 module و490 سطر اختبارات.

## المهارات اللي الصفحة دي بتبيّنها

تصميم معماري لأداة تقييم، فصل المسؤوليات (agent / tools / world / grader)، تصميم واجهات (protocols)، وـ determinism by construction.

</div>

