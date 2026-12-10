# SF-018 · Unchecked status encoded as not revoked

**Status**: `draft` ｜ **Family**: B · Uncounted Absence ｜ **Confidence**: high ｜ **as of** 2026-12-10

> **One line.** A revocation status that was never checked is stored as revoked=false, so absence of a check reads as a clean result.

## Symptom

The check stays green and no log complains. A revocation status that was never checked is stored as revoked=false, so absence of a check reads as a clean result. Found by outsider red-team rerun on 2026-12-10 against the four-value receiver matrix (open-review-bench FOUR_VALUE.md).

## Why it is silent

Of the four parts — *something to check*, *a way for absent to count*, *a signal that can prove the claim*, *an oracle that keeps discriminating* — the oracle stops discriminating: bad input and good input produce the same green result, so nothing downstream can notice.

## Minimal reproduction

```python
record = {'revoked': False}  # default; status endpoint never called
```

Observed: receiver allows — Expected after fix: `NOT EVALUABLE` until a status check with a timestamp exists.

## Self-check

For every revoked=false in records, ask for the check timestamp and source; a missing timestamp is this pattern.

## Fix

Store status as checked-at plus result; no check record means NOT EVALUABLE, never ALLOW.

| Negative control | Expected result |
|---|---|
| Feed the malformed/stale/unchecked input above | the check now refuses with NOT EVALUABLE or STALE, never ALLOW |

## Related

- SF-006 undeclared not checked; SF-005 neutral marker not counted. Four-value verdict: NOT EVALUABLE.
- Taxonomy: [`../docs/taxonomy.md`](../docs/taxonomy.md)

---

## 中文要点

- **一句话**：从没查过撤销状态，却存成 revoked=false。
- **为什么会静默**：缺检查被编码成干净结果，接收方无从分辨。
- **怎么自查**：查每条 revoked=false 的检查时间和来源。
- **修法要点**：状态必须带检查时间；无记录一律 NOT EVALUABLE；负对照：删掉检查记录必须拦住。
