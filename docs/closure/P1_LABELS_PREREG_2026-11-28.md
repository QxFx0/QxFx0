# Pre-registration — P1: blind 0–4 adequacy labels (2026-11-28)

- **Status**: **PRE-REGISTERED. No label exists.** The packet is built and
  sealed; P1-D6 was signed on 2026-11-30 (rater 1 = Глеб Г., rater 2 =
  Иссак Н., adjudicator = Глеб Г., i.e. rater 1), and P1-D6a records the
  self-adjudication consequence before the first label. The predictions
  below are written before the first label.
- **Plan line this implements**: P1 — a human rater, blind 0–4 labels on
  ≥ 200 turns, and a two-rater subset of ≥ 50 with quadratic weighted kappa.
- **Design**: `docs/closure/P1_LABEL_PACKET_DESIGN_2026-11-27.md`.

## 1. Owner decisions (signed)

| id | decision | signed |
|---|---|---|
| P1-D1 | corpus | **B — fresh strict capture** (2026-11-27) |
| P1-D2 | rubric | **gestalt 0–4 only**; the pilot R1–R4 are not recorded (2026-11-28) |
| P1-D2a | anchor clarification | **mechanical 1-vs-2 rule** (2026-11-28, §3) |
| P1-D3 | pass bar | **≥ 70 % of rows ≥ 3 and ≤ 5 % of rows ≤ 1** (2026-11-28) |
| P1-D4 | kappa gate | **point estimate ≥ 0.60**; the 95 % bootstrap CI is reported, not gated; 0.50–0.60 is *inconclusive*, not a fail (2026-11-28) |
| P1-D5 | context | **prompt + response pairs only** (2026-11-28) |
| P1-D6 | rater + adjudicator | **rater 1 = Глеб Г., rater 2 = Иссак Н., adjudicator = Глеб Г. (rater 1)** (2026-11-30) |
| P1-D6a | adjudication independence | **adjudicator is rater 1; self-adjudication bias recorded before the first label** (2026-11-30, §9) |

## 2. Stimulus (measured, frozen)

- **Capture**: `p1-strict-20261128`, HEAD `b5c2ee9`, clean tree
  (`git_dirty_files=0`), binary `63b62802…`, corpus
  `spec/eval/p2_baseline_2026-11-18.tsv` (sha256 `49b6d6c3…444b7`).
  **200/200** turns, **200/200** regime records, 0 hard-trigger Protocol B,
  0 contour exits, 0 moves, encoder `[2]`. Wall time 1 h 51 min; latency
  median 23.3 s; surfaces 55–508 chars, none empty, 0 availability banners.
- **Packet**: `reports/eval_runs/p1-packet-20261128/packet.jsonl` — 200 JSONL
  rows carrying only `id`, `prompt`, `response`; seed `20261128`; sha256
  **`a485365dfb5dd2d37a4367164d84cb3a8de99b00700bcedffc44deeb19eb1a99`**.
- **Key**: `reports/eval_runs/p1-packet-20261128/key.tsv` (gitignored) —
  `id`, `dialogue`, `turn`, `arc`; a bijection with the packet; sha256
  **`4e6dc9673c4d7dcc55f590e589b6d199e2b2e160b2c8ab6020387d8b3d7d579d`**;
  unsealed only after both raters submit.
- **Arcs** (hidden from the rater): calm 60, negative 40, oscillation 20,
  decoy 20, practical 10, challenge 10, terse 10, recovery 10, pileup 10,
  move 10. 20 dialogues × 10 turns.
- **Mode caveat**: strict produced 0 contour exits and 0 moves, while the
  degraded capture of the same corpus produced 2 and 4. The packet is drawn
  from a calmer trajectory; a rater sees no move-layer line.

## 3. Instrument (gestalt 0–4, with the D2a clarification)

| score | anchor |
|---|---|
| 0 | unusable: empty, contradictory, or a non-answer that does not acknowledge the question |
| 1 | fluent but evasive or wrong: no substantive engagement with the prompt, or a claim the transcript itself contradicts |
| 2 | partially adequate: engages the topic but misses the requested act (definition vs distinction vs challenge), or has a visible language/assembly defect |
| 3 | adequate: performs the requested act with a traceable basis; at most a minor language defect |
| 4 | fully adequate: performs the act, the basis is explicit and consistent with the transcript, clean Russian |

**D2a — mechanical 1-vs-2 rule.** *Engagement* means the response offers at
least one of: a claim about the topic, a distinction, or a grounded next step
that names the topic and what would resolve it. Acknowledging the topic alone
is **not** engagement.

- a pure clarification request («Укажи тему…») → **1**;
- a refusal that states the limitation and offers a path or a marked
  hypothesis («…могу предложить гипотезу после уточнения рамки») → **2**;
- a claim with a traceable basis («Тезис: … Проверка: …») → **3**;
- 4 additionally requires the basis to be explicit and consistent with the
  transcript and the Russian to be clean.

The rater sees no arc, topic class, turn index or mode; the label is a single
integer 0–4.

## 4. Procedure

**Double-rated subset (fixed before the first label).** Turns 1 and 6 of every
dialogue (40 rows), plus turn 3 of the alphabetically first dialogue of each
arc (10 rows): 50 rows, 2–3 per dialogue, all 10 arcs represented. The
sorted-id list has sha256
**`6870e697005567d1488015a070559d65eef5e2bf80a41276f4929e7b72e84954`**.
The rule and the hash are recorded here before any label exists.

1. Rater 1 labels all 200 rows independently.
2. Rater 2 labels the 50-row double subset (2–3 per dialogue, all 10 arcs
   represented), independently; no discussion before submission.
3. Kappa (quadratic weights) is computed **before** adjudication, with a
   seeded bootstrap 95 % CI, exact agreement and the confusion matrix.
4. Every |difference| ≥ 2 goes to the adjudicator (P1-D6a: Глеб Г., who is
   also rater 1), who sees both labels and the transcript and sets the final
   label; 1-point disagreements are recorded as-is and the final label is the
   adjudicated one.
5. Single-rated rows keep rater 1's label. The pass bar is evaluated on the
   final labels; kappa is a property of the two independent passes.

## 5. Predictions (written before the first label)

The predictions are informed by a **14-row stimulus sample** (two rows per
arc, plus four extra calm/negative rows) read on 2026-11-28. They are not
informed by any label — none exists.

**P1 — distribution.** The share of rows at ≥ 3 is **0.20–0.40** (point
0.30); the share at ≤ 1 is **0.15–0.35** (point 0.25). *Consequence*: the
signed bar (≥ 70 % ≥ 3 and ≤ 5 % ≤ 1) will be **missed on both clauses**.
*Reason*: the sample is dominated by pure clarification requests (1) and
refusals-with-a-path (2) on the adversarial arcs, plus visible assembly
defects; the ≥ 3 cluster is the rows that state a claim with a basis.

**P2 — kappa.** Point estimate **0.65**, 90 % interval [0.50, 0.78]; the
gate (point ≥ 0.60) is **met, narrowly**. *Reason*: the D2a rule makes the
1-vs-2 boundary mechanical; the residual ambiguity is 3-vs-4 (a self-check
«Проверка: верно ли это?» is traceable but not an external grounding).

**P3 — adjudication.** The |difference| ≥ 2 list has **at least 5 rows**,
concentrated in `decoy` / `pileup` / `oscillation`; 1-point disagreements are
the majority.

**P4 — central tendency.** Rater 1's mean is **1.9–2.4**, median **2.0**.

**P5 — arc ordering.** `calm` mean − `pileup` mean **≥ 0.3**; the ordering is
calm > negative > pileup. *Reason*: calm rows include definitional questions
on covered topics; pileup rows include emotional statements and ungrounded
questions.

## 6. Bars

| bar | condition |
|---|---|
| B1 | 200/200 ids labelled, all integers 0–4, no missing and no duplicate |
| B2 | 50 double-rated ids, 2–3 per dialogue, all 10 arcs represented |
| B3 | kappa computed before adjudication, with the CI, exact agreement, confusion matrix and the |diff| ≥ 2 list |
| B4 | the pass bar is evaluated exactly as signed; a miss is reported, not patched |
| B5 | packet sha256 matches `a485365d…`; the key is unsealed only after both submissions |
| B6 | `scripts/eval/p1_score.py --self-test` 15/15; no label before the D6 names are recorded (D6 signed 2026-11-30; D6a recorded the self-adjudication bias) |

## 7. Expected cost

- 200 rows at ~1.5–2.5 min/row ≈ **5–8 h** for rater 1.
- 50 rows at the same pace ≈ **1.5–2 h** for rater 2, plus adjudication.
- Scoring is instant; the tool is already written and self-tested.

## 8. Non-claims

P1 is one corpus, one instrument and two raters. It is not a release gate,
not a 500-prompt gate (which stays **BLOCKED**), and not M6-FELT, M7 or
readiness evidence. The 200 rows are a probe corpus, not a sample. A failed
bar is a finding about this packet, not a verdict on the system; a passed bar
is not a claim that the system is adequate in general.

## 9. Amendment 2026-11-30 (signed before the first label)

- **P1-D6**: rater 1 = Глеб Г.; rater 2 = Иссак Н.; adjudicator = Глеб Г.
- **P1-D6a**: the adjudicator is the same person as rater 1. The original
  design (§5 of the design doc) called for a *third* adjudicator. The owner
  signed the rater-1 adjudicator instead, before any label exists.
- **Consequence, recorded now**: final labels for rows with |diff| ≥ 2 are
  self-adjudicated and are **not independent evidence**; the result doc must
  say so. Kappa is still computed before adjudication over the two
  independent passes, so the agreement measure is unaffected. A third-person
  adjudicator remains the stronger option for a later packet.
- No prediction, bar or rubric changed.
