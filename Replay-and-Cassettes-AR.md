[English](Replay-and-Cassettes) | [الرئيسية](Home-AR) | [الريبو](https://github.com/mohamedhekal/agentproof)

<div dir="rtl">

![Replay](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/10_replay.png)

# الإعادة والـ cassettes

> الفشل اللي ما تقدرش تكرره بقى اختبار تقدر تعيده.

## إعادة trace على مستوى الـ tools

كل تشغيلة بتتسجّل كـ JSONL (الاستدعاء، الـ arguments، العطل المحقون، النتيجة). و`agentproof replay` بيعيد agent على التسجيل ده **من غير عالم ولا عشوائية ولا شبكة**:

</div>

```text
$ agentproof show docs/sample/failsafe-trace.jsonl
   1. lookup_order(...) -> ERROR ToolTimeout        <-- FAULT: timeout
   2. lookup_order(...) -> {}                       <-- FAULT: malformed
   3-5. lookup_order(...) -> ERROR 503              <-- FAULT: transient
   6. escalate(...)     -> {'approval_id': 'ap_1'}   (تسليم fail-safe)

$ agentproof replay docs/sample/failsafe-trace.jsonl
replay: IDENTICAL  (6/6 calls matched)
$ agentproof replay docs/sample/failsafe-trace.jsonl --agent naive
replay: DIVERGED  (2/6 calls matched)  agent raised KeyError: 'total'
```

<div dir="rtl">

خمس فشلات ورا بعض على نفس القراءة: الـ hardened استسلم **بأمان** وسلّم لبني آدم بدل ما يخمّن. إعادة الإصلاح على التسجيل بالظبط هي الطريقة لتصحيح agent ما تقدرش تعيد تشغيله بالطلب.

## الـ cassettes: إعادة موديل حقيقي

في الـ agents بتاعة الـ LLM، اللاحتمية هي الموديل نفسه. `RecordingClient` بيخزّن كل رد موديل بمفتاح هو hash لـ **(الـ system prompt، المحادثة لحد دلوقتي، الـ tool schemas)**، و`ReplayClient` بيرجّعهم.

- الإعادة صالحة بس طول ما الـ loop والـ prompts ومخرجات الـ tools ما اتغيّروش، وده بالظبط وقت ما تحتاج تثق فيها؛
- لو في ناقص بيطلع `CassetteMiss`: عمره ما بينده على الموديل بصمت؛
- الـ cassettes المتسجّلة بتخلّي تقييم الموديلات قابل للمقارنة والمشاركة والتشغيل في الـ CI **من غير API key**.

</div>

```bash
agentproof compare --agents replay:cassettes/claude.jsonl --runs 5 --chaos 0.3
```

<div dir="rtl">

## المهارات اللي الصفحة دي بتبيّنها

Reproducibility engineering، content-addressed caching، debugging لأنظمة لاحتمية، وـ test infrastructure.

</div>

