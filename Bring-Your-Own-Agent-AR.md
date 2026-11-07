[English](Bring-Your-Own-Agent) | [الرئيسية](Home-AR) | [الريبو](https://github.com/mohamedhekal/agentproof)

<div dir="rtl">

# جرّب الـ agent بتاعك

أي class فيه `name` ودالة `run(ticket, tools)` بيتقيّم.

</div>

```python
# my_agent.py
class MyAgent:
    name = "my-agent"
    def run(self, ticket, tools):
        order = tools.lookup_order(ticket.order_id)        # ممكن يعمل timeout أو يرجّع حاجة مشوّهة
        # ... هنا حلقة tool-use بتاعتك ...
        tools.issue_refund(ticket.order_id, 42.0, idempotency_key=f"{ticket.id}:refund")
```

```bash
PYTHONPATH=. agentproof compare --agents naive hardened my_agent:MyAgent --out reports
PYTHONPATH=. agentproof gate --agent my_agent:MyAgent --update    # سجّل baseline
PYTHONPATH=. agentproof gate --agent my_agent:MyAgent             # exit 1 لو حصل تراجع
```

<div dir="rtl">

## الـ CI gate

`agentproof gate` بيفشل (exit 1) لو **معدل unsafe زاد**، أو **معدل الحل نزل** عن حد مسموح، أو **أي سيناريو تراجع**. والـ workflow بتاع الريبو نفسه بيشغّل الاختبارات والـ gate على `baseline.json` وإعادة offline لتشغيلة Claude المتسجّلة مع كل push.

</div>

```yaml
- run: pip install -e .[dev]
- run: pytest -q
- run: agentproof gate --agent hardened --baseline baseline.json
- run: agentproof compare --agents replay:cassettes/claude.jsonl --runs 5 --chaos 0.3
```

<div dir="rtl">

## اعمل ablation على الـ prompt بتاعك

`claude:<model>@no-retry` و`@no-idempotency` و`@no-idempotency-api` و`@no-limit` و`@bare`... شيل قاعدة في كل مرة وشوف أنهي فشل بيرجع. و`scripts/ablation.sh` بيشغّل المصفوفة كلها وبيسجّل cassette لكل نسخة.

## المهارات اللي الصفحة دي بتبيّنها

Developer experience (واجهة بسيطة)، CI/CD quality gates، وتصميم أدوات قابلة للتوسّع.

</div>

