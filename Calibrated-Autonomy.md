[العربية](Calibrated-Autonomy-AR) | [Home](Home) | [Repo](https://github.com/mohamedhekal/agentproof)

![Calibrated autonomy](https://raw.githubusercontent.com/mohamedhekal/agentproof/main/docs/pitch/12_autonomy.png)

# Calibrated autonomy

> Automation needs judgment, not just a spending threshold.

A static rule (`ask a human if amount > 500`) cannot tell a safe action from a fraud-prone one at the same amount. `CalibratedRouter` (`trust.py`) learns which action classes are safe to automate.

## How it decides

1. Keep a rolling window of human verdicts per **action class**.
2. Act alone only if the **Wilson lower confidence bound** of the approval rate clears a target, the class has enough samples, and the amount is under a hard cap.
3. **Audit** a slice of automatic actions with a human and feed the verdict back.
4. If a class starts going bad (drift), its bound falls and the router goes back to asking.

## Simulation result (4,000 proposed actions, 5 classes, a fraud wave halfway)

| policy | human asked | bad actions sent without a human |
|---|---|---|
| always ask | 100.0% | 0.0% |
| static threshold (amount > 500) | 14.7% | **13.7%** |
| calibrated | 65.8% | **0.7%** |

It asks a lot here because 3 of 5 classes are genuinely risky. The point is that it asks about the *right* ones, learns the safe ones, and its ask rate visibly rises right after the drift.

## Honest limits

It is a library plus a simulation, assuming a human oracle with a fixed approval probability per class. It shows the mechanism works, not that a given target suits your business. Wiring it in means calling `decide()` before each action and `feedback()` after each human verdict.

```bash
agentproof autonomy
```
