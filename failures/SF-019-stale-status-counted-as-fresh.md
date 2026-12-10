# SF-019 · Stale status counted as fresh

**Status**: `draft` ｜ **Family**: D · Drifting Oracle ｜ **Confidence**: high ｜ **as of** 2026-12-10

> **One line.** A status answer older than its freshness window is still counted as current, so a revoked grant keeps passing until someone notices the clock.

## Symptom

The check stays green and no log complains. A status answer older than its freshness window is still counted as current, so a revoked grant keeps passing until someone notices the clock. Found by outsider red-team rerun on 2026-12-10 against the four-value receiver matrix (open-review-bench FOUR_VALUE.md).

## Why it is silent

Of the four parts — *something to check*, *a way for absent to count*, *a signal that can prove the claim*, *an oracle that keeps discriminating* — the oracle stops discriminating: bad input and good input produce the same green result, so nothing downstream can notice.

## Minimal reproduction

```python
age_s = 5400; window_s = 300; ok = status == 'good'  # age never compared
```

Observed: `ALLOW` on a 5400s-old answer — Expected after fix: `STALE`, refresh before acting.

## Self-check

Pick the last status answer used for a decision; compare its age with the stated window. No window stated is also this pattern.

## Fix

Compare age with window at decision time; over window is STALE (refresh), distinct from missing evidence (supply).

| Negative control | Expected result |
|---|---|
| Feed the malformed/stale/unchecked input above | the check now refuses with NOT EVALUABLE or STALE, never ALLOW |

## Related

- SF-013 stale copy contaminates check; SF-015 stale reference rot. Four-value verdict: STALE.
- Taxonomy: [`../docs/taxonomy.md`](../docs/taxonomy.md)

---

## 中文要点

- **一句话**：过期状态答案仍被当新鲜状态用。
- **为什么会静默**：只看状态值不看年龄，撤销在窗口外继续放行。
- **怎么自查**：拿最近一次决策的状态答案比年龄与窗口。
- **修法要点**：决策时比年龄，超窗给 STALE 刷新；负对照：把答案改旧必须拦住。
