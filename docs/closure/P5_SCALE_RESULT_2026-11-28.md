# P5-A result — state-integrity scale, unit and reference (2026-11-28)

- **Status**: implementation landed; pre-matrix verification green. The full
  landing matrix is recorded in §6 after it runs (this document is committed
  before the matrix so the code and the evidence share one tree).
- **Pre-registration**: `docs/closure/P5_SCALE_PREREG_2026-11-28.md`.
- **ADR**: `docs/adr/0057-state-integrity-scale-and-reference.md`
  (Proposed → **Accepted** in this change set).
- **Owner decisions**: 2026-11-27 interpretation **A** (fix the unit and the
  reference; no threshold, consumer or wire key changes); 2026-11-28 the
  reference definition signed as proposed (`R0(m,c) = log1p(m) + 0.5·log1p(c)`,
  `R*` = measured median 14.5201, no mode dependence, seven floors unchanged).

## 1. What changed

| file | change |
|---|---|
| `src/QxFx0/Self/StateIntegrity.hs` | exported pure total `referenceStateIntegrity :: Int -> Int -> Double`; Haddock block stating the unit (one weighted nat of the `log1p` functional) and `R0(m,c)` |
| `src/QxFx0/Types/RuntimeRegime.hs` | `currentMathVersion` 6 → 7, version-7 comment marked **documentary** |
| `test/Test/Suite/SelfStateIntegrity.hs` | 7 new pins: closed-form `R0(398713,10)` at 1e-12, literal 14.0949 at 1e-4, `R0(0,0) = 0`, negative-input clamp, monotonicity in `m` and `c`, `R0` is not a constant, and `R0` equals the functional at `t = 0` on a real blanket |
| `docs/closure/MATH_CHANGE_PROTOCOL.md` | row 7, evidence = the pre-registration + the equivalence lock + the `R0` pins |
| `docs/adr/0057-...md` | Status Accepted; §1.1 and §6 record the measured results |
| `docs/closure/P5_SCALE_RESULT_2026-11-28.md` | this document |

**Not touched**: the seven thresholds, `csStability`, `lowEnergyThreshold`,
`stateIntegrityGateThreshold`, `cpStateIntegrityFloor`,
`emStateIntegrityStructuralFloor`, every wire key (`ceScalar`,
`ceComponents`, `cc*`, `cw*`, `cg*`, `trcConatusEnergy`), every snapshot,
every routing decision.

## 2. Predictions vs measured

**P1 — reference arithmetic — PASS.** `referenceStateIntegrity 398713 10 =
14.0949522994`, which is `log1p 398713 + 0.5·log1p 10` to the last bit;
`R0(0,0) = 0`.

**P2 — no behaviour change — PASS.** Equivalence lock
`reports/eval_runs/p5-lock-20261128/` (gitignored): the 12 corpus rows
(`p2-def-01` t1–t10, `p2-def-02` t1–t2), the same session ids as the strict
capture, fresh DB per arm, strict mode. Pre arm = the first 12 traces of
`p1-strict-20261128` (binary `63b62802…`, HEAD `b5c2ee9`); post arm = the
P5-A binary `e95bdc97…`. Comparator
`scripts/eval/trace_equivalence.py` with the default ignores plus
`trcRegimeVersion`: **12/12 traces identical, 0 differing paths**. Without
the version ignore the only differing path is `trcRegimeVersion: 6 != 7` on
all 12 traces. **12/12 surfaces byte-identical.**

**P3 — the reference is not a magic number — PASS after finding F1.** See §3.

**P4 — the distribution still matches the definition — PASS.** On the
200-turn strict capture `p1-strict-20261128` (pre-P5): 20/20 first turns have
`ccTurns = 0` and `siScalar == ccMorphology + ccIdentity` **exactly**;
`m = 398 715`, `c = 10`; `R0 = 14.0949523`; the 200-turn range is
`[14.0949523, 14.6705986]`, inside the pre-registered bound
`[R0, R0 + 0.25·log1p(10)] = [14.0949523, 14.6944261]`; the max equals
`R0 + 0.25·log1p(9)` to 1e-12 (the deepest dialogue has 10 turns, so `t ≤ 9`);
10 distinct values; median 14.520102.

**P5 — snapshots and suites — PASS (matrix numbers in §6).**
`render_snapshots.py --check` 11/11; the docs gate and
`check_architecture.sh` are green; the focused `SelfStateIntegrity` suite is
22/22.

## 3. Findings

**F1 — the first red check did not fail (pin defect, fixed).** The first
attempt mutated the expected value to `referenceStateIntegrity 398712 10`
against the literal 14.0949 at a 1e-4 tolerance. It **passed**, because
`log1p(398712)` and `log1p(398713)` differ by 2.5·10⁻⁶, two orders of
magnitude below the tolerance. A pin that cannot see a one-unit error in `m`
does not protect the reference from becoming a magic number. The pin now
asserts the closed form at 1e-12; the same mutation then fails **exactly**
the one pin `reference R0: measured runtime point` (22 cases, 1 failure),
and the restored tree is 22/22 green. The literal 14.0949 stays as the
four-decimal measured point, explicitly labelled as non-discriminating.

**F2 — the strict capture measures `m = 398 715`, not 398 713.** The
degraded P4 census derived 398 713; the strict capture of the same corpus
derives 398 715 from `expm1(ccMorphology)`. `R0` moves by 5·10⁻⁶
(14.0949473 → 14.0949523). No floor, tolerance or snapshot moves. The ADR
records both.

**F3 — the four-decimal rendering is inconsistent.** The exact value is
14.0949523: truncated it is 14.0949, rounded it is 14.0950. The ADR used
both in different places; this result and the ADR now state the exact value
and call the truncation/rounding out. The closed-form pin is authoritative.

## 4. Evidence paths (gitignored unless stated)

- `reports/eval_runs/p1-strict-20261128/` — the 200-turn strict capture
  (binary `63b62802…`, HEAD `b5c2ee9`, clean tree, corpus `49b6d6c3…`).
- `reports/eval_runs/p5-lock-20261128/` — the 12-turn post arm, `pre.jsonl`,
  `equivalence.json`, `equivalence-with-version.json`.
- `reports/eval_runs/p1-packet-20261128/` — the P1 blind packet (unrelated to
  P5, built from the same capture; packet sha256 `a485365d…`).

## 5. Non-claims

P5-A does not calibrate the floors, does not make them reachable, and does
not claim the scalar is a measured psychological quantity. It fixes the unit
and the reference so that interpretation B can be pre-registered against a
defined scale. The 200-turn numbers are probe corpora, not samples. The
500-prompt gate stays **BLOCKED**; M6-FELT, M7 and release readiness are not
upgraded.

## 6. Landing matrix

Matrix `matrix-20261128` on HEAD `92f9f9e` (clean tree; content hash
`9b0aac8af9753d86ef239bfa898211312f89bfeaf1b39da2ae0d8bcf347acc28`),
2026-11-28T14:08:16Z → 19:44:51Z, **10/10 steps exit 0**, tree
byte-identical start→end:

| step | cases | wall |
|---|---|---|
| unit | 1 897 | 81 s |
| fast | 1 999 | 3 422 s |
| property | 245 | 32 s |
| integration | 47 | 619 s |
| main-http | 23 | 541 s |
| slow-http | 23 | 568 s |
| slow-lifecycle | 11 | 449 s |
| main-runtime | 106 | 5 222 s |
| slow-state | 50 | 3 896 s |
| slow-runtime | 106 | 5 363 s |
| **total** | **4 507** | **5 h 36 min** |

The P4 matrix was 4 493; the difference is the 7 new `R0` pins in each of
unit and fast (+14). The main core slice (1 261 cases) was **not** re-run —
the same OOM contour as every landing since 2026-10-28; `M5Regime` and
`SelfStateIntegrity` also live in unit and fast, so the version bump is
covered there. The main-runtime leg spent 87 min (one long render turn), not
a stall; it completed green.
