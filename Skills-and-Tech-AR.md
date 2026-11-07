[English](Skills-and-Tech) | [الرئيسية](Home-AR) | [الريبو](https://github.com/mohamedhekal/agentproof)

<div dir="rtl">

# المهارات والتقنية

اللي الشغل ده بيبيّنه، مع الملف أو النتيجة اللي بتثبته.

| المهارة | الدليل |
|---|---|
| **هندسة اعتمادية الـ agents** (idempotency، retries محدودة، validation، تسليم fail-safe) | `agents.py`؛ الـ hardened بيحافظ على 0.0% unsafe عند كل مستويات الـ chaos لحد 0.5 |
| **تصميم Chaos / fault injection** (writes غامضة، تسليم مكرر، payloads مشوّهة) | `toolbox.py`، [جدول الأعطال](Chaos-Engine-AR) |
| **تصميم التقييم** (grading على الحالة، أمان مقابل نتيجة، pass^k، حتمية بـ seeds) | `scenarios.py` و`runner.py`، [نموذج التقييم](Grading-Model-AR) |
| **تحليل الأسباب الجذرية** (تفكيك رقم كبير لأسبابه الحقيقية) | [دراسة حالة](Case-Study-AR): 28.1% = 19 + 19 + 7 |
| **تصميم تجارب / ablation** (تغيير متغيّر واحد؛ اكتشاف إن الـ schema سرّبت القاعدة وإصلاح التجربة) | [تحليل الـ prompt](Prompt-Ablation-AR) |
| **دمج LLM** (صيغ Anthropic وOpenAI، parallel tool calls، backoff، record/replay) | `llm.py` و`tests/test_openai_http.py` |
| **Reproducibility** (cassettes بـ hash، traces بتتعاد، seeds) | `cassettes/`، والـ CI بيعيد موديل حقيقي offline |
| **نمذجة البيانات** (claims بمحورين زمنيين، provenance، حل التعارض) | `brain/`، [عقل الشركة](Company-Brain-AR) |
| **إحصاء تطبيقي** (حد Wilson، التراجع عند drift، تحفّظات rule-of-three) | `trust.py` وأقسام الحدود |
| **تفكير أمني** (prompt injection، حدود الثقة، النص الغريب = بيانات) | `prompt_injection_in_order_note` و`wrong_recipient` |
| **حرفية الاختبارات** (48 test منهم سيرفر HTTP مزيّف بيفحص البروتوكول) | `tests/` |
| **CI/CD quality gates** | `.github/workflows/ci.yml` و`agentproof gate` |
| **كتابة تقنية أمينة** (كل ادعاء مع حدوده) | كل صفحات `docs/`، [أسئلة وحدود](FAQ-and-Limits-AR) |

## الـ Stack

Python 3.10+ (standard library بس في الـ runtime)، pytest، GitHub Actions، Anthropic Messages API، OpenAI Chat Completions، traces بصيغة JSONL، ورسومات SVG متولّدة من غير dependencies. حوالي 2,300 سطر في 18 module و490 سطر اختبارات.

## الدور اللي ده بيقابله

Agents في الـ production، evals الناس بتستخدمها فعلاً عشان تقرر إيه يتشحن، ذاكرة بتشيل شهور من السياق على داتا تشغيلية مش نضيفة، وموافقات بتنده بني آدم في اللحظة الصح: كل واحدة منهم module هنا، جنبه رقم وحدّ معلن.

</div>

