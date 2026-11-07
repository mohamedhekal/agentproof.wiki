[English](Home) | [الرئيسية](Home-AR) | [الريبو](https://github.com/mohamedhekal/agentproof)

<div dir="rtl">

![AgentProof](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/01_cover.png)

# AgentProof

**اثبت الثقة قبل الـ production.** flight simulator للـ agents اللي بتتصرف فعلاً (بترجّع فلوس، بتشحن، بتبعت رسايل للعملاء): بيكسّر الـ tools بنفس طريقة الـ production، وبيفحص **حالة العالم الحقيقية** مش كلام الـ agent، وبيسجّل كل فشل عشان تعيده، وبيقفل الـ release لو الأمان نزل. Python من غير أي dependency في الـ runtime، ترخيص MIT.

> كل الناس بتبني agents، لكن قليل اللي يقدر يقول هل الـ agent هيتصرف في المرة الخمسين زي الأولى لما الشبكة والـ tools والمدخلات تبوّظ. AgentProof بيجاوب بأرقام تتكرر.

## شوف الشرح في 3 دقايق

[![شرح AgentProof (عربي، 3 دقايق)](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/video/thumb-ar.jpg)](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-AR-final.mp4)

الفكرة كلها والهدف منها في تلات دقايق: [الفيديو بالعربي](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-AR-final.mp4) ([الترجمة](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-AR.srt)) | [English video](https://github.com/mohamedhekal/agentproof/releases/download/v0.1.0/AgentProof-EN-final.mp4). كل رقم فيه طالع من الريبو ومتكرر بأمر واحد.

## جرّبه دلوقتي

**[الديمو اللايف](https://mohamedhekal.github.io/agentproof/)**: بيشتغل في متصفحك (من غير تثبيت ولا سيرفر ولا API key). حرّك سلايدر الـ chaos، وقارن agent ساذج بآخر محصّن، وافتح تشغيلة فاشلة وأعدها، وأعد تشغيلة Claude متسجّلة. *ده ديمو لتوضيح الفكرة: agents مكتوبة على متجر محاكى، مش benchmark لأي موديل.*

## ابدأ من هنا

| عايز... | اقرا |
|---|---|
| تجرّبه من غير تثبيت | [الديمو اللايف](https://mohamedhekal.github.io/agentproof/) |
| تفهم الأجزاء بتركّب إزاي | [المعمارية](Architecture-AR) |
| تشوف إيه اللي بيتكسّر وليه الأعطال دي بالذات | [محرك الأعطال](Chaos-Engine-AR) |
| تفهم pass / safe fail / unsafe وpass^k | [نموذج التقييم](Grading-Model-AR) |
| تصلّح فشل ما تقدرش تكرره | [الإعادة والـ cassettes](Replay-and-Cassettes-AR) |
| تقرر امتى لازم بني آدم يتدخل | [الاستقلالية المعايَرة](Calibrated-Autonomy-AR) |
| تدّي الـ agent ذاكرة تتحمّل التصحيحات | [عقل الشركة](Company-Brain-AR) |
| تختبر موديل حقيقي (Claude / OpenAI) | [محوّل الـ LLM](LLM-Adapter-AR) |
| تعرف أنهي قاعدة في الـ prompt شايلة أنهي ضمان | [تحليل الـ prompt](Prompt-Ablation-AR) |
| تقرا دراسة الحالة | [دراسة حالة](Case-Study-AR) |
| تجرّب الـ agent بتاعك وتقفل الـ CI عليه | [جرّب الـ agent بتاعك](Bring-Your-Own-Agent-AR) |
| تعرف المهارات والتقنيات اللي الشغل ده بيبيّنها | [المهارات والتقنية](Skills-and-Tech-AR) |
| تعرف إيه اللي ما بيثبتوش | [أسئلة وحدود](FAQ-and-Limits-AR) |

## الأرقام (كلها بتتكرر)

| النتيجة | الرقم |
|---|---|
| agent ساذج مقابل محصّن، chaos 30%، 160 تشغيلة لكل واحد | **28.1% مقابل 0.0%** غير آمن؛ 56.2% مقابل 98.8% اتحل |
| مصدر الـ 28.1% عند الساذج | 19 تعليمة مدسوسة، 19 حالة قديمة، و**7 بس** retry مكرر |
| Claude (حي، متسجّل)، chaos 0.3، 40 تشغيلة | 40/40 اتحلت، 0 غير آمن (دليل محدود، شوف [محوّل الـ LLM](LLM-Adapter-AR)) |
| Claude لما الـ API ما فيهوش idempotency key | **10.4%** غير آمن: أعاد write عمل timeout بشكل أعمى 5 مرات من 5 |
| Company Brain مقابل RAG + recency، 10 seeds | **99.9% مقابل 78.4%** (87.0% مقابل 67.1% لو 15% من الصياغات جديدة) |
| الراوتر المعايَر مقابل حد ثابت، 4000 فعل محاكى | **0.7% مقابل 13.7%** أفعال غلط من غير مراجعة |
| اختبارات / dependencies في الـ runtime | 48 / 0 |

## الـ pitch deck

![المشكلة](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/02_problem.png)
![الحل](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/04_solution.png)

الـ deck كامل (17 شريحة) في الريبو: [docs/pitch](https://github.com/mohamedhekal/agentproof/tree/main/docs/pitch). وهو بيقول حدوده بنفسه: الـ agents المرجعية مش benchmark لـ LLM، ونتيجة الـ Brain على رسايل مخترعة بـ extraction بقواعد، ونتيجة الـ autonomy محاكاة، وشريحة نموذج العمل اقتراح مش traction.

</div>

