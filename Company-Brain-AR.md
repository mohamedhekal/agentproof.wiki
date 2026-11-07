[English](Company-Brain) | [الرئيسية](Home-AR) | [الريبو](https://github.com/mohamedhekal/agentproof)

<div dir="rtl">

![Company Brain](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/11_company_brain.png)

# عقل الشركة (Company Brain)

> ذاكرة بتتحمّل التصحيحات.

الـ agents اللي بتشتغل شهور محتاجة ذاكرة تفضل **صح** لما الحقايق تتغير. الـ embed-and-retrieve ما يعرفش يفرّق بين حقيقة اتبدّلت وحقيقة حالية، وما يقدرش يجاوب "كنا مصدّقين إيه في مارس؟"، ولا يقول الإجابة جت منين.

## النموذج: سجل claims بمحورين زمنيين

كل رسالة بتتحول لـ **claim** له محورين: *valid time* (امتى الحقيقة صح في العالم) و*system time* (امتى عرفناها وامتى بطّلنا نصدّقها). التصحيحات والتواريخ بأثر رجعي ("اعتباراً من أول مارس") والتراجع ("تجاهل رسالتي الأخيرة") بتعيد كتابة المعتقدات **من غير ما تمسح التاريخ**. وكل إجابة معاها provenance، والتعارض بين المصادر في نفس اليوم بيتعلّم وبيتحل بسلطة المصدر.

</div>

```text
$ agentproof brain --explain "Cairo Textiles" terms
  O0172 [finance ] heard 2026-01-26  true from 2026-01-26  claim      '30'  believed
  O0173 [whatsapp] heard 2026-01-26  true from 2026-01-26  claim      '60'  believed  <- تعارض، finance أقوى من whatsapp
  O0309 [finance ] heard 2026-03-19  true from 2026-03-19  claim      '15'  RETRACTED 2026-06-25
  O0532 [finance ] heard 2026-06-25  true from 2026-03-19  correction '30'  believed
current answer: '30'  (from O0532, finance)
```

<div dir="rtl">

## الـ benchmark (داتا مخترعة)

حوالي 540 رسالة لكل seed (WhatsApp / email / CRM / sales / finance؛ إنجليزي وعربي مصري؛ أخطاء إملائية؛ كلام جانبي بيذكر عملاء من غير ما يقول حقيقة)، و300 سؤال لكل seed (القيمة الحالية، القيمة *في تاريخ فات*، وإيه اللي كنا *مصدّقينه* في تاريخ فات). متوسط 10 seeds.

| النظام | الكل | الصعب | provenance | بيعلّم التعارض |
|---|---|---|---|---|
| **brain** | **99.9%** | **99.8%** | **99.9%** | recall 100% |
| RAG + recency | 78.4% | 73.4% | 75.5% | أبداً |
| RAG top-1 | 37.3% | 32.4% | 16.6% | أبداً |

"الصعب" = الخاصية فيها تغيير بأثر رجعي أو تصحيح أو تراجع أو تعارض. الـ baselines خدت فلتر تاريخ ونفس الـ extractor، فالفرق هو المعمارية.

## الجزء الأمين

الـ extractor بقواعد ومظبوط على صياغات الـ generator، فالـ 99.9% سقف مش توقع. مع `--unseen` جزء من الرسايل بيستخدم صياغة ما شافهاش:

| صياغة جديدة | brain | RAG + recency | RAG top-1 |
|---|---|---|---|
| 0% | 99.9% | 78.4% | 37.3% |
| 15% | 87.0% | 67.1% | 36.0% |
| 30% | 76.3% | 59.7% | 35.7% |

نموذج الذاكرة بيحافظ على تفوّقه وهو الـ extraction بيضعف. والـ extractor دالة واحدة قابلة للاستبدال (`extract(text, clients)`)؛ وفي الـ production ده مكان الـ LLM.

## المهارات اللي الصفحة دي بتبيّنها

نمذجة بيانات bitemporal، provenance وـ audit trails، conflict resolution، retrieval baselines (TF-IDF)، وتصميم benchmark عادل بيعلن حدوده.

</div>

