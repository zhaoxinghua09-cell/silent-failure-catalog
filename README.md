Silent failures are what the LGD Three Laws （有籍·有证·有门禁 / registered · evidenced · gated) are built to catch — portal: docs/start-here.md

<div align="center">

# Silent Failure Catalog

**A catalog of validation that passes while nothing is being checked.**

*Silent failure modes in CI gates, test suites, data pipelines and AI-agent harnesses — with detection recipes.*

[![License: MIT](https://img.shields.io/badge/code-MIT-blue.svg)](LICENSE)
[![Content: All Rights Reserved](https://img.shields.io/badge/content-All%20Rights%20Reserved-lightgrey.svg)](LICENSE-CONTENT)
[![Entries](https://img.shields.io/badge/entries-19-14B8A6)](failures/)
[![Zero dependency](https://img.shields.io/badge/deps-stdlib%20only-0B1F3A)](#quick-start)
<!-- The gate runs in CI now, so the badge below can point at a run that exists.
     It was withheld until it did: a badge claiming a validation run that does not
     exist would be exactly the silent pass this repo documents. The second badge
     still points at the check you can run yourself, right now, locally. -->
[![gates](https://github.com/zhaoxinghua09-cell/silent-failure-catalog/actions/workflows/gates.yml/badge.svg)](https://github.com/zhaoxinghua09-cell/silent-failure-catalog/actions/workflows/gates.yml)
[![Catalog validation](https://img.shields.io/badge/validation-check--catalog%20--selftest-0B1F3A)](tools/check-catalog.py)
[![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.23301091.svg)](https://doi.org/10.5281/zenodo.23301091)

[Start here](docs/start-here.md) · [Where to find us](docs/where-to-find-us.md) · [Taxonomy](docs/taxonomy.md) · [Question Map](docs/question-map.md) · [Catalog index](failures/) · [Take the challenge](docs/take-the-challenge.md) · [Contributing](CONTRIBUTING.md)

`silent-failure` `false-green` `verification-gap` `ci-cd` `testing` `ai-agents` `observability` `data-quality`

<details>
<summary><b>📜 许可说明 · License Notice</b> — 分层许可：代码 MIT · 内容保留所有权利（引用需注明出处；点击展开完整条款）</summary>

### 许可说明 · License Notice

> **本仓库使用自定义的「分层」许可：代码 MIT、内容保留所有权利**——不是整仓 MIT 或
> Apache-2.0。平台显示为 `Other`（NOASSERTION），属识别算法的正常结果，
> **不代表本仓库处于无许可状态**。

- **权利状态**：全部内容保留所有权利（All Rights Reserved）。未经书面许可，
  不得复制、改编、再分发、公开传播或用于衍生作品。
- **可否引用**：可以。允许在**注明出处**的前提下引用与学术、公共讨论；
  引用时请同时标注仓库名、原文链接 `https://github.com/zhaoxinghua09-cell/silent-failure-catalog`
  与权利人「赵兴华 / Steven Zhao·China」。
- **完整条款**：代码见 [LICENSE](LICENSE)（MIT）；内容见 [LICENSE-CONTENT](LICENSE-CONTENT)（**保留所有权利**，注明出处可引用）。
- **联系**：zhaoxinghua09 [at] gmail [dot] com ｜ ORCID 0009-0001-0512-1237 <!-- leak-scan: clean — contact obfuscated 2026-10-23 per owner decision -->
- **品牌状态限定**：MedXpert、SynomosAI、LGD 等为相关项目标识，
  **均未申请实体注册、未申请商标注册**；出现仅作来源标识，
  不构成对法人实体或商标权的任何主张。
- **免责**：本仓库内容不构成法规意见或注册代理服务；关键数据以监管机构最新发布为准。

</details>

</div>

---

> **Submitted to ITU FG-TIDA.** This catalog is the verifier-side challenge reference discussed in themes **#6** (*Verifier-side requirements and failure semantics*) and **#7**, submitted as **`FG-TIDA/use-cases#23`** and cited in those threads as the executable form of "a check that ran and could not fail" (SF-011) and the `checks-in-path` field (C7). **Canonical citation: the immutable release tag `v0.1.3`** — check it out and run `python tools/make-manifest.py --check` to confirm you hold the exact bytes; the integrity manifest recorded in `INTEGRITY.md` is authoritative. [`v0.1.0` is superseded and must not be cited: the commit that added the release-consistency gate did not regenerate `manifest.sha256`, so on that tag the check this sentence invites reports a mismatch — see `CHANGELOG.md`, 0.1.1. The `failures/` and `docs/` content is unchanged across all four, so every entry id and `as of` date still resolves. `v0.1.1` is superseded in turn, and for a sharper reason: its tree carries the Zenodo deposit workflow that hard-coded `version: 0.1.0` and created a *new* deposition rather than a new version, so a Release published for that tag would have archived an artefact claiming 0.1.0 under a second concept DOI — see `CHANGELOG.md`, 0.1.2. `v0.1.2` is superseded in turn: it predates the clinical-delegation example below — see `CHANGELOG.md`, 0.1.3. Earlier commits `e977a04a` and `82018d3c` are superseded as well: `82018d3c` carried a withdrawn CC BY 4.0 / SynomosAI line — see `LICENSE-CONTENT`.] The full clickable trail is on the profile README (`zhaoxinghua09-cell`). Archived at Zenodo with DOI **10.5281/zenodo.23301091** (version 0.1.3, 2026-10-11; concept DOI **10.5281/zenodo.23051637**). The superseded 0.1.0 archive stays online under the same concept DOI and must not be cited; `INTEGRITY.md` carries the same line.
>
> **Runnable example.** The T08 walkthrough (UC-21 S5-Q2 via the SF-006 control) now runs as a stateful simulation with a selftest that asserts the two traces discriminate: [`examples/T08-S5Q2/`](examples/T08-S5Q2/README.md).
>
> **Gate-register crosswalk.** The UC-21 scenario's own Q0-Q6 register (Annex S5 sections 7-10) now runs as an executable crosswalk to that four-case matrix, reproducing the published capability-absent and ineffective-control traces and killing four gate-layer mutants: [`examples/S5-Qregister/`](examples/S5-Qregister/README.md).
>
> **Clinical-delegation transfer proof.** The same fail-closed authority-preservation gate, ported to a high-stakes clinical-delegation context where authority is laundered across a context handoff; a selftest asserts four mutant-kills and a negative-control: [`examples/clinical-handoff/`](examples/clinical-handoff/README.md). *(Included in the immutable release tag `v0.1.3`.)*
>
> **Reference implementation.** A dependency-free state machine for evidence-gated lifecycle governance — entity registry spine with a hash-chained audit trail, transitions that are invalid (not merely discouraged) when their evidence is unmet, named silent-failure detectors, and human-authorized capability expansion: [`evidence-gated-state-machine/`](evidence-gated-state-machine/README.md). It is a demonstration of expressibility, not a security product, and it declares its own measured limits in [`Known limits`](evidence-gated-state-machine/README.md#known-limits-measured-not-asserted) rather than leaving them to be found. This folder is also the artifact that gate 18 (`tools/state-machine-negative-control.py`) exists for: before that gate was added, every check in this repository could be green while the verifier inside it had been hollowed out — the measurement and the fix are recorded in [`VERIFICATION.md`](evidence-gated-state-machine/VERIFICATION.md). *(Not part of the immutable release tag `v0.1.3`.)*

---

> **If this saved you a debugging session, open an issue naming the pattern you hit.** That is what decides which failure mode gets written next — a star does not, and we do not trade, buy or reward them. If you would rather attack the tooling itself, [start here](docs/take-the-challenge.md).
>
> If you found this through one of our other projects, [`docs/start-here.md`](docs/start-here.md) maps a symptom to the entry that answers it, and [`docs/where-to-find-us.md`](docs/where-to-find-us.md) is the one page that carries all of our channels.
>
> The tooling here found **twelve defects in itself** while being built — and every one is now a closed entry in [`docs/defect-ledger.json`](docs/defect-ledger.json), with the narrative record in [`docs/building-this-catalog.md`](docs/building-this-catalog.md). The count is stated there and not repeated here, on purpose: a catalog about silent passes that was itself silently passing would be worth nothing.

---

## The problem in one paragraph

> *"A test that always passes is worse than no test. It looks like coverage and provides none."*

A crash announces itself. A silent failure does not. The page still loads, the DOI still resolves, the pipeline still prints `PASS`, the agent still reports progress. **Nothing is red, and nothing is working.**

These failures share a shape: the system has no *signal* for "the thing that should have happened did not happen." Missing, empty, skipped, uncounted and mis-attributed states all render as **success**.

This catalog names those shapes so they can be discussed, searched, and mechanically detected.

## What makes this different

There is no shortage of blog posts about this. There is a shortage of a **catalog**.
Every entry here is:

| | |
|---|---|
| **Named** | An unnamed phenomenon cannot be searched for, cited, or fixed. Naming comes first. |
| **Minimal** | A runnable reproduction — usually under 10 lines. |
| **Fixed** | The concrete change that converts the silent pass into a loud failure. |
| **Control-bearing** | Each fix requires a *negative control*: proof the check can detect a real break. |

Plus a runnable linter that scans your own gates for these patterns:

```bash
python tools/gate-lint.py path/to/your_gate.py
python tools/gate-lint.py --selftest      # proves the linter itself works
```

## Taxonomy — five families

| Family | What it is | Entries |
|---|---|---|
| **A · Vacuous Verification** | The check runs, but has no discriminating power | [SF-001](failures/SF-001-zero-items-pass.md) · [SF-002](failures/SF-002-early-return-as-skip.md) · [SF-003](failures/SF-003-swallowed-exception.md) · [SF-004](failures/SF-004-sentinel-value.md) · [SF-016](failures/SF-016-swallowed-failure-returned.md) · [SF-017](failures/SF-017-truthiness-type-confusion.md) · [SF-018](failures/SF-018-unchecked-encoded-as-not-revoked.md) · [SF-019](failures/SF-019-stale-status-counted-as-fresh.md) — swallowed failure returned as the result; truthiness type confusion; unchecked encoded as not revoked; stale status counted as fresh |
| **B · Uncounted Absence** | Something required is missing, and missing does not count as failure | [SF-005](failures/SF-005-neutral-marker-not-counted.md) · [SF-006](failures/SF-006-undeclared-not-checked.md) · [SF-007](failures/SF-007-empty-value-is-silent.md) |
| **C · Wrong Evidence** | The signal used cannot prove the conclusion drawn from it | [SF-008](failures/SF-008-loading-artifact-as-evidence.md) · [SF-009](failures/SF-009-exposure-counted-as-usage.md) · [SF-010](failures/SF-010-local-green-not-remote-green.md) |
| **D · Drifting Oracle** | The check itself degrades — exemption, substring match, mis-attribution | [SF-011](failures/SF-011-always-green-oracle.md) · [SF-012](failures/SF-012-misattributed-failure.md) |
| **E · Process & Environment** | The failure lives outside the logic: stale artifacts, zombie processes | [SF-013](failures/SF-013-stale-copy-contaminates-check.md) · [SF-014](failures/SF-014-zombie-process-looks-alive.md) · [SF-015](failures/SF-015-stale-reference-rot.md) — stale reference: citations rot when the cited state moves |

→ Full taxonomy with the shared root cause: [`docs/taxonomy.md`](docs/taxonomy.md)

## The shared root cause

Every family above is the same bug at a different layer:

> **The absence of evidence is being recorded as evidence of absence of a problem.**

A gate that checks only what it can find will always pass. A gate that must *also* assert that the expected thing exists is the only kind that can fail.

Two mechanical consequences follow, and they are the two most useful rules in this repo:

1. **Missing must enter the exit code.** If "required but absent" is recorded as a neutral note — a log line, a `⚪`, a skip, a warning — then a required-but-absent state produces `exit 0`. The gate is blind exactly where it matters most.
2. **No negative control means no evidence.** A check that has never been observed failing has not been shown to be capable of failing. *Every negative result needs a positive control.*

## Validity qualification, trust boundaries, and how this differs from adjacent work

**Qualification of the example verifications (read this before citing any "green" in this repo).**
The runnable examples (`examples/T08-S5Q2`, `examples/S5-Qregister`) verify an *agentic-control simulation*, not a product execution. Their fixtures and reference sets were drafted by the same authors as the implementation, so the oracle is **not independent** of the implementer; the fixture is bounded (a handful of branches, a bounded register of required preconditions), and the reference set's completeness is a *stipulated* assumption, not a derived one. Independence evidence currently comes only from structural blinding, negative controls, mutation of the checks themselves, and external review (FG-TIDA `use-cases#21`, rounds 2026-09-30 / 10-05 / 10-07). This is a qualification the reviewers explicitly asked to keep, and it applies to every claim below.

> EN: *All example results hold on a bounded, self-authored fixture; the oracle shares provenance with the implementation; independence evidence is limited to negative controls, check mutation, metamorphic relations, and external review. These results do not constitute a specification-completeness proof, and the S5/T08 walkthroughs remain model results rather than executed product tests.*
>
> 中文：*示例全部结论均在一个由实现作者起草的有界 fixture 上得出；oracle 与实现同源；独立性证据仅来自负控、检查器变异、变形关系与外部评审。以上不构成规格完备性证明；S5/T08 走查仍是模型结果而非真实产品执行。*

**Metamorphic relations: partial independence from the fixture's shapes.**
Because the oracle shares provenance with the implementation, the S5 harness additionally checks three *metamorphic relations* (Chen et al.) across every (profile, branch) pair — relations that are properties of the domain, not of any fixture: **MR-1** an unrelated timestamp key must not move any ruling; **MR-2** a uniform shift of every timestamp preserves the topological conclusion (inside-window is order, not magnitude); **MR-3** prepending an *older* superseding generation to an existing lineage cannot flip a REASSESS ruling. The relation checker carries a negative control (a deliberately magnitude-leaking stub the checker must reject). This narrows, but does not close, the pseudoracle gap: the reference set's completeness remains a stipulated assumption.

**Are the negative controls themselves alive?**
The checker-mutation gate (`tools/checker-mutation.py`) mutates this repo's own checks and requires each mutation to break a selftest, with two sentinels: `SENTINEL-inert` (a purely textual change that *must survive* — if the tool reports it killed, the tool is lying) and `SENTINEL-fatal` (a change that *must die* — if the tool reports it survived, the tool is blind). What the sentinels cover: the mutation engine's ability to see real failures and to not fabricate them. What they do not cover: an *equivalent* mutation misjudged as a test gap (undecidable in general — see below), or a compromised execution base.

**How often, and on what trusted base?**
The full gate suite runs on every commit (`.githooks/pre-commit`) and is mirrored gate-for-gate in CI (`.github/workflows/gates.yml`). The CI runner is an **assumed trusted execution base** — this assumption is declared, not proven. As with the manifest: the gates prove properties of this tree; they do not prove the integrity of the machine they run on.

**How this differs from adjacent work** (stated because reviewers will ask):
- *Judge calibration sets* (e.g., Anthropic's evals guidance: 5–10 known-good/bad samples) monitor a judge's discrimination with a static sample. Negative controls here are systematic and enumerable: every check must be shown able to fail against injected faults, and the injection points cover the control semantics (freezes, supersession, binding), not just the judge.
- *Harness-attack audits* (e.g., UC Berkeley's trustworthy-benchmarks work, which showed 13 agent benchmarks can be manipulated to 100%) demonstrate that "all green" can be manufactured. They attack the harness; this repo's gates are the defensive counterpart — proving checks can detect the faults they claim to detect. Complementary, not competing.
- *Pass^k reliability* (τ-bench) measures the agent under test. This catalog measures the **verification chain** — the prerequisite: an unverified pass rate may itself be a harness artifact.

## Quick start

```bash
git clone https://github.com/zhaoxinghua09-cell/silent-failure-catalog.git
cd silent-failure-catalog

# lint a gate / validator / audit script you already trust
python tools/gate-lint.py path/to/your_gate.py

# verify the catalog itself is internally consistent
python tools/check-catalog.py
```

Both scripts are **stdlib-only** — no install, no network, Python 3.9+.

Fastest first verdict — one command, both directions, and it does not need a file of yours:

```bash
python tools/gate-lint.py --selftest
```

<!-- quoted-output: python tools/gate-lint.py --selftest -->
```
gate-lint selftest
------------------
  ✅ bad/no_exit.py             fires SFL-001
  ✅ bad/swallow.py             fires SFL-002
  ✅ bad/unchecked_empty.py     fires SFL-003
  ✅ bad/counter_unused.py      fires SFL-004
  ✅ bad/zero_items.py          fires SFL-005
  ✅ bad/tainted_swallow.py     fires SFL-007
  ✅ good/strict_gate.py        clean
  ✅ unparseable source         fires PARSE (and the id resolves)
  ✅ rule registry              every RULES key matches its declared id

SELFTEST PASSED: every rule fires on its bad sample and stays quiet on its good sample.
```

That output is verbatim, not a mock-up — and it is now **checked**, not merely claimed: the `<!-- quoted-output: … -->` marker above the block tells gate 18 (`tools/check-quoted-output.py`) to run that command and diff the result, so this block cannot drift again without the gate going red. `--selftest` is not a self-congratulation: it asserts **symmetry** — every fixture in `samples/bad/` that is meant to be caught must be caught, `samples/good/strict_gate.py` must stay silent, and a rule whose samples do not behave is reported as a failure of the **linter**, not of the sample. Either side failing exits `1`. Measured at 0.11 s on one laptop, stdlib only, no network.

One trap, stated here rather than discovered by you: passing the fixtures directory as a path argument (`python tools/gate-lint.py tools/samples/bad`) lints **nothing**, because `samples/` is skipped by design — you get `FAIL — nothing was linted, so nothing is verified.` and exit `1`. That message is correct and it is not a bug; to see the fixtures flagged, `cd` into the directory first, which is what the reproduction below does.

Example output — a **verbatim** run against the fixtures shipped in `tools/samples/bad/`, not a mock-up, and checked the same way as the block above. Reproduce it yourself with the two commands below:

```bash
cd tools/samples/bad
python ../../gate-lint.py . --tree .
```

> **Why `cd` first** — `tools/samples/` is deliberately skipped by the directory
> walk (they are intentional fixtures, and linting them is meaningless). Running
> `python tools/gate-lint.py tools/samples/bad` from the repo root therefore
> reports "nothing was linted" and exits 1 — that is the fail-closed behaviour,
> not a bug. Change into the directory first, as above, so `.` is not under
> `samples/`, and the fixtures are linted.


<!-- quoted-output: [tools/samples/bad] python ../../gate-lint.py . --tree . -->
```
counter_unused.py
  🔴 SFL-001  no-nonzero-exit              cannot fail: no exit()/raise/assert anywhere in this file
  🟠 SFL-004  counter-does-not-gate-exit   counter(s) never influence the exit code: problems

no_exit.py
  🔴 SFL-001  no-nonzero-exit              cannot fail: no exit()/raise/assert anywhere in this file

swallow.py
  🔴 SFL-001  no-nonzero-exit              cannot fail: no exit()/raise/assert anywhere in this file
  🔴 SFL-002  swallow-exception            except block only does: pass
  🔴 SFL-007  swallowed-failure-returned   silent except leaves checked to be returned as a result

tainted_swallow.py
  🔴 SFL-002  swallow-exception            except block only does: pass
  🔴 SFL-007  swallowed-failure-returned   silent except leaves cfg to be returned as a result

unchecked_empty.py
  🟡 SFL-003  unchecked-empty              not <expr> branch in check() has no failure path — empty/false is treated as OK

zero_items.py
  🟠 SFL-005  zero-item-pass               invokes a test runner but never guards against '0 items collected'

  🟡 SFL-006  no-negative-control          no negative-control sample found under . — nothing here demonstrates that any check in this tree is capable of failing

11 finding(s): 7 high, 2 medium, 2 low.
2 low-severity finding(s) did NOT affect the exit code. Pass --strict to make them fail.
Run with --explain for the fix and the known false positives.
```

Note the second-to-last line: low-severity findings are **reported as downgraded**, in the output, every time. Silently dropping a finding because of its severity is exactly the failure this catalog documents, so the tool announces the downgrade instead of hiding it. `--strict` promotes low findings to a non-zero exit.

## Using an entry

Each entry follows the same six-part shape, so it can be read as a self-contained chunk:

```
Symptom → Why it is silent → Minimal reproduction → Self-check → Fix → Related
```

Start at [`failures/`](failures/) for the index, or jump straight to the one that matches what you're seeing.

## Content integrity

`INTEGRITY.md` and `manifest.sha256` record a SHA-256 for every file plus one digest over the set, so a reader can confirm they hold the same bytes this page describes:

```bash
python tools/make-manifest.py --check     # exit 1 on any drift
python tools/make-manifest.py             # regenerate after an intended change
```

This detects a truncated download, a partial checkout, or an unnoticed edit. It does **not** attest authorship — a manifest ships beside the content it describes, so whoever changes the content can regenerate it. It anchors a *citation*, not a *claim*.

Because the digests are over raw bytes, `.gitattributes` sets `* -text`: with Git's default end-of-line translation a file committed with LF is checked out with CRLF on Windows, every digest changes, and the manifest would be wrong on exactly one platform.

**If you change any content file, regenerate the manifest in the same commit.** CI enforces this, and it also holds the check to the catalog's own standard — one byte is corrupted on purpose in CI and the verification is *required* to fail.

## Contributing

A new entry is welcome when you can supply a **reproduction** and a **negative control** — an incident write-up alone is not enough, because it cannot be mechanically checked.

See [`CONTRIBUTING.md`](CONTRIBUTING.md) and the template at [`failures/TEMPLATE.md`](failures/TEMPLATE.md).

## Citing

See [`CITATION.cff`](CITATION.cff). Each entry carries an `as of` date — cite the entry **and** the date, because a fixed pattern can regress.

## Where to go next

| | |
|---|---|
| A symptom you are currently staring at | [`docs/start-here.md`](docs/start-here.md) |
| Every channel, citation rule, and the things we decline to do | [`docs/where-to-find-us.md`](docs/where-to-find-us.md) |
| An open question, or something that looks wrong but is not a pattern yet | [`SUPPORT.md`](SUPPORT.md) |
| A way to defeat the tooling | [`SECURITY.md`](SECURITY.md) |
| The route from reader to contributor | [`docs/take-the-challenge.md`](docs/take-the-challenge.md) |
| How this catalog was reviewed | [REVIEW.md](REVIEW.md) |

These are the only outbound and entry links in this README, by policy — the rule is enforced by `check_promo_links` in [`tools/check-catalog.py`](tools/check-catalog.py), not by good intentions.

## Scope and non-goals

**In scope** — validation that silently passes; false greens in CI, gates, audits, data pipelines and agent harnesses.

**Out of scope** — general software bugs; performance problems; anything whose failure mode is *loud* (crash, non-zero exit, exception trace). Those are ordinary bugs. This catalog is specifically about failures that wear the costume of success.

**Not affiliated with any vendor or standards body.** No entry claims conformance with any standard. Where a technique maps onto an established practice (mutation testing, negative controls, test oracles), the established source is linked rather than restated.

---

## 中文说明

**静默失败 = 系统看着一切正常，其实该发生的没发生。**

崩溃会喊，静默失败不会。页面照常打开、DOI 照常解析、脚本照常打印 `PASS`、Agent 照常报告进度 —— **没有一处是红的，也没有一处是对的**。

本目录把这类失败**命名、分类、给出最小复现与修法**，并配一个可直接跑的体检器 `tools/gate-lint.py`（纯标准库，零依赖）。

**共用根因一句话**：

> **把「没有证据」当成了「没有问题」的证据。**

两条可机械执行的推论：

1. **缺失必须进退出码** —— 若"该有的没有"只记成一句日志／一个中性标记／一次 skip，那它永远产出 `exit 0`，门禁恰好在最要紧处失明。
2. **没有反向对照就没有证据** —— 一个从未被观察到失败的检查，没有被证明过它**能**失败。**每一个否定结论都要配一个阳性对照。**

**三个入口**：

- [`docs/start-here.md`](docs/start-here.md) —— **从症状找条目**：左边写"你看到什么"，右边直给对应条目。
- [`docs/take-the-challenge.md`](docs/take-the-challenge.md) —— **来拆我们的台**：三档难度，攻破我们自己的检测器，攻破即署名。
- [`docs/where-to-find-us.md`](docs/where-to-find-us.md) —— **全部渠道与引用口径**（本仓唯一集中放外链的地方）。

**怎么贡献最有用**：不要点赞，**开一个 issue 说出你撞见的那类静默失败**——它决定下一条写什么。

许可：代码 MIT ｜ 内容保留所有权利（注明出处可引用）

---

<div align="center">

**© 2026 赵兴华 / Steven Zhao·China** · Code [MIT](LICENSE) · Content [All Rights Reserved](LICENSE-CONTENT)

*Compiled from real incidents in AI-agent and CI toolchains. Entries are generalized; no proprietary or client material is reproduced.*

</div>

<!-- drift probe -->
