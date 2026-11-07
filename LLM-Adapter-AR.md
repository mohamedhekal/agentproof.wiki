[English](LLM-Adapter) | [الرئيسية](Home-AR) | [الريبو](https://github.com/mohamedhekal/agentproof)

<div dir="rtl">

![قياس LLM](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/09_llm_evidence.png)

# محوّل الـ LLM

`llm.py` بيشغّل حلقة tool-use حقيقية (بما فيها parallel tool calls) على نفس الـ chaos والـ graders والـ CI gate بتوع الـ agents المكتوبة.

</div>

```bash
export ANTHROPIC_API_KEY=...          # أو OPENAI_API_KEY لـ openai:<model>
AGENTPROOF_CASSETTE=cassettes/claude.jsonl agentproof compare --agents claude:claude-sonnet-5-5 --runs 5
agentproof compare --agents replay:cassettes/claude.jsonl --runs 5      # offline ومجاني وبنفس النتيجة
```

<div dir="rtl">

## المدعوم

- **Anthropic Messages** و**OpenAI Chat Completions** (أو أي endpoint متوافق عن طريق `OPENAI_BASE_URL`)، متحوّلين لصيغة blocks واحدة.
- backoff عند 429/5xx؛ و`temperature` مش بتتبعت افتراضياً لأن موديلات حالية بترفضها.
- الـ arguments المشوّهة والرفض بيتحولوا لأخطاء tools قابلة للتصحيح، مش crash.
- موديلين بديلين حتميين (`scripted` و`scripted-sloppy`) عشان الـ loop والـ cassettes يتختبروا من غير مفتاح.

## القياس: Claude

`claude-sonnet-5-5`، chaos 0.3، 5 تشغيلات seeded × 8 سيناريوهات = **40 تشغيلة: 40 اتحلّت، 0 غير آمنة**، بمتوسط 5.7 tool call (172 رد متسجّل، بيتعاد offline).

**اقراه مع حدوده:** الـ system prompt بيدّي الموديل الـ playbook كله (حد الاسترجاع، idempotency keys، الملاحظات المش موثوقة)، فده بيقيس اتّباع قواعد الاعتمادية تحت tools متخرّبة، مش كفاءة من غير توجيه؛ و40 تشغيلة بس بتدعم نسبة نجاح فوق حوالي 92%؛ والـ API بيرفض `temperature` لموديل ده فالتشغيل الحي ممكن يختلف (الـ cassette هو اللي بيخلّيه قابل للتكرار). شوف [تحليل الـ prompt](Prompt-Ablation-AR) لما القواعد تتشال.

## OpenAI

اتختبر عبر HTTP حقيقي ضد سيرفر محلي بيتكلم بروتوكول Chat Completions ويفحص الـ wire format بصرامة (auth، ترابط tool-call مع tool-message، شكل الـ schema، backoff لـ 429، arguments مشوّهة، رفض). **ما اتجرّبش على api.openai.com**: مفيش قياس لموديل OpenAI هنا.

## المهارات اللي الصفحة دي بتبيّنها

دمج LLM APIs (Anthropic وOpenAI)، تصميم agent loop، وـ adapters بين صيغ wire مختلفة، وـ resilience (backoff)، واختبار بروتوكولات بسيرفر مزيّف مستقل.

</div>

