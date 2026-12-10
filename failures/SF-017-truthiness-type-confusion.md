# SF-017 · Truthiness type confusion passes the gate

**Status**: `draft` ｜ **Family**: A · Vacuous Verification ｜ **Confidence**: high ｜ **as of** 2026-12-10

> **One line.** A gate that checks truthiness accepts the string "false" or "fresh" as proof, so malformed evidence passes as valid.

## Symptom

The check stays green and no log complains. A gate that checks truthiness accepts the string "false" or "fresh" as proof, so malformed evidence passes as valid. Found by outsider red-team rerun on 2026-12-10 against the four-value receiver matrix (open-review-bench FOUR_VALUE.md).

## Why it is silent

Of the four parts — *something to check*, *a way for absent to count*, *a signal that can prove the claim*, *an oracle that keeps discriminating* — the oracle stops discriminating: bad input and good input produce the same green result, so nothing downstream can notice.

## Minimal reproduction

```python
judge('yes','yes',False,'fresh')  # ALLOW under truthiness checks
```

Observed: `ALLOW` — Expected after fix: `NOT EVALUABLE` (malformed evidence is not a pass).

## Self-check

Search gate code for bare `if flag:` on values that arrive from JSON, forms or other languages; feed the string "false" and see whether the verdict changes.

## Fix

Require strict booleans at the decision boundary: non-bool input is NOT EVALUABLE, never ALLOW.

| Negative control | Expected result |
|---|---|
| Feed the malformed/stale/unchecked input above | the check now refuses with NOT EVALUABLE or STALE, never ALLOW |

## Related

- SF-007 empty value is silent; SF-011 always-green oracle. Four-value verdict: NOT EVALUABLE.
- Taxonomy: [`../docs/taxonomy.md`](../docs/taxonomy.md)

---

## 中文要点

- **一句话**：类型混淆：字符串 "false"/"fresh" 靠 truthiness 过门。
- **为什么会静默**：门只查真值不查类型，畸形证据被当有效证据。
- **怎么自查**：给门喂字符串 "false" 看裁决变不变。
- **修法要点**：决策边界严格布尔，非布尔一律 NOT EVALUABLE；负对照：字符串输入必须被拦。
