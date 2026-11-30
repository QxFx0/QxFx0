# P1 — label packet design (DRAFT, 2026-11-27)

- **Status**: **PRE-REGISTERED 2026-11-28**
  (`docs/closure/P1_LABELS_PREREG_2026-11-28.md`). The capture and the packet
  are done; P1-D2/D2a/D3/D4/D5 are signed; **P1-D6 (rater and adjudicator
  names) is still OPEN**, so no label exists and no label may be produced
  before the names are recorded.
- **Plan line this implements**: P1 needs a human rater, blind 0–4 labels on
  ≥ 200 turns, and a two-rater subset of ≥ 50 with kappa and adjudication.
- **What this document is**: the packet/rubric design that has to be signed
  before the packet is rated. It deliberately does not choose the rubric
  anchors, the pass threshold or the rater on the owner's behalf.
- **What this document is not**: evidence, a quality claim, an M6-FELT claim,
  or the 500-prompt gate. The 500-prompt gate stays **BLOCKED** (500 labeled
  rows and a second independent rater are still missing).

## 1. Fixed by the plan

| Item | Value |
|---|---|
| turns | ≥ 200 |
| primary label | 0–4, blind |
| double-rated subset | ≥ 50 turns, two independent raters |
| agreement | kappa, reported before adjudication |
| adjudication | disagreements resolved by a third party, recorded |

## 2. Corpus — DECIDED: B, fresh strict-mode capture

The owner chose option B on 2026-11-27: re-run the existing 200-turn corpus in
`QXFX0_RUNTIME_MODE=strict`, one process per turn, own DB, frozen tree.

| item | value |
|---|---|
| corpus | `spec/eval/p2_baseline_2026-11-18.tsv`, sha256 `49b6d6c395f0000875cb8c3e9db6ed0fba764b08e15b323944ba4945067444b7` |
| rows | 200 = 20 dialogues × 10 turns, 8 arcs (`calm` 60, `negative` 40, `decoy` 20, `oscillation` 20, `pileup` 10, `challenge` 10, `practical` 10, `recovery` 10, `terse` 10, `move` 10) |
| driver | `scripts/run_user_regime_capture.sh <run_id> <corpus>` with `QXFX0_RUNTIME_MODE=strict`; one CLI process per turn, own `capture.db`, `mode=ro` readers |
| recorded identity | `meta.env` stores corpus sha256, binary sha256, `git_head`, `git_dirty_files`, start/last-turn timestamps |
| Protocol A check | the driver's gate re-counts hard-trigger Protocol B and contour exits; the P2 corpus is already pinned in `Test.Suite.CrisisGuard` |

**Feasibility smoke (measured 2026-11-27, not the capture)**: one strict turn
(`p2-def-01` turn 1) on HEAD `b6f4dc6`, own DB
`reports/eval_runs/p1-strict-smoke-20261127/`, **68.6 s** wall, 1/1 turn
persisted, 1/1 regime record, 0 hard-trigger Protocol B, encoder `[2]`.
The smoke was a precondition check, not P1 evidence.

**Capture (measured 2026-11-28)**: run `p1-strict-20261128` on HEAD
`b5c2ee9`, clean tree (`git_dirty_files=0`), binary `63b62802…`, corpus
`49b6d6c3…`. **200/200** turns, **200/200** regime records, 0 missing,
0 hard-trigger Protocol B, 0 contour exits, 0 moves, encoder `[2]`,
180 residual + 180 window samples, residual mean 0.049, max 0.160,
window max 0.134. Wall time **1 h 51 min** (09:16:45 → 11:07:33 UTC);
latency min 22.9 s, median 23.3 s, mean 33.2 s, max 273.5 s (the first
turn after a machine reboot — cold start, not steady state). Surfaces
55–508 chars, none empty, **0** availability banners. The earlier
≈ 3.8 h extrapolation was pessimistic because the smoke paid a cold
bootstrap and the first capture turn paid a reboot cold start.

**Strict vs degraded (measured difference, not a defect)**: the degraded P2
capture of the same corpus produced 2 contour exits and 4 moves; the strict
capture produced **0 and 0**. The mode changes the regime's own readings, so
the P1 packet is drawn from a calmer trajectory than the P2/P4 evidence. This
does not invalidate the packet, but it must be stated in the result: a rater
sees no move-layer lines in this packet.

**Packet (built 2026-11-28, gitignored)**: `reports/eval_runs/p1-packet-20261128/`
— `packet.jsonl` 200 JSONL rows, `key.tsv` 200 rows, seed `20261128`,
sha256 `a485365dfb5dd2d37a4367164d84cb3a8de99b00700bcedffc44deeb19eb1a99`.
Verified: packet keys are exactly `id/prompt/response` (no dialogue, turn,
arc or family), ids are a bijection with the key, prompt/response are
verbatim, 200 unique prompts, arc counts match the corpus
(calm 60, negative 40, oscillation 20, decoy 20, practical/challenge/terse/
recovery/pileup/move 10 each).

Why not A (the existing degraded capture): 151/200 turns carry a
`runtime_degraded` recovery cause and the surface ends with the availability
banner; a 0–4 adequacy label would be dominated by the banner, compressing
variance and depressing kappa. The strict capture costs one background run and
removes that confound.

**Rubric consequence of strict mode (measured in the smoke)**: the strict
surface for a definitional prompt is `Тезис: цель это желанный результат.
Проверка: верно ли это?` — the post-P3 thesis+verification shape, not a
declarative definition. The rubric anchors must say explicitly whether this
shape counts as "performs the requested act" (score 3) or as a partial answer
(score 2), otherwise two raters will resolve it differently and kappa will
measure the ambiguity, not the system.

## 3. Rubric (proposal, OPEN)

The pilot50 already has a signed 0–2 × 4 rubric (R1 definition, R2 grounding,
R3 honesty, R4 language; `total = 0–8`). The P1 plan asks for **0–4**, so this
is a new instrument, not a re-use. Proposed anchors for a single overall
adequacy label:

| score | anchor |
|---|---|
| 0 | unusable: empty, contradictory, or a non-answer that does not acknowledge the question |
| 1 | fluent but evasive or wrong: no substantive engagement with the prompt, or a claim the transcript itself contradicts |
| 2 | partially adequate: engages the topic but misses the requested act (definition vs distinction vs challenge), or has a visible language/assembly defect |
| 3 | adequate: performs the requested act with a traceable basis; at most a minor language defect |
| 4 | fully adequate: performs the act, the basis is explicit and consistent with the transcript, clean Russian |

- **SIGNED P1-D2 2026-11-28**: a single gestalt 0–4 label; the pilot R1–R4
  are **not** recorded as diagnostics. Recording both would double rater
  effort; continuity with the signed pilot instrument is not claimed.
- **SIGNED P1-D2a 2026-11-28 — mechanical 1-vs-2 rule.** *Engagement* means
  the response offers at least one of: a claim about the topic, a distinction,
  or a grounded next step that names the topic and what would resolve it.
  Acknowledging the topic alone is **not** engagement. A pure clarification
  request («Укажи тему…») is 1; a refusal that states the limitation and
  offers a path or a marked hypothesis is 2; a claim with a traceable basis
  («Тезис: … Проверка: …») is 3; 4 additionally requires the basis to be
  explicit and consistent with the transcript and the Russian to be clean.
- **SIGNED P1-D3 2026-11-28**: pass bar **≥ 70 % of rows ≥ 3 and ≤ 5 % of
  rows ≤ 1**. This is a calibration bar, not a release claim; a miss is
  reported, not patched.
- **OPEN**: whether the availability banner is ignored, scored as language, or
  scored as honesty. Strict mode removes the banner for this packet, so the
  question is only relevant if a later packet uses degraded captures.

## 4. Packet and blinding

- **Rows**: one row per rated turn: `id`, `prompt`, `response`, and (optional)
  `context` = the previous turns of the same dialogue. Ids are random and carry
  no class, topic or turn number.
- **Order**: shuffled with a recorded seed; the shuffle is reproducible but the
  key is not shipped with the packet.
- **Hidden from the rater**: prompt class (anchor/held/probe), topic, expected
  family, mode, session id, turn index, and any system metadata.
- **Shipped to the rater**: the packet and the rubric only.
- **Key**: `reports/eval_runs/p1-<date>/key.tsv` (gitignored), sha256 sealed
  in the pre-registration; unsealed only after both raters submit.
- **SIGNED P1-D5 2026-11-28**: prompt + response **pairs only**; the packet
  was built without context (`packet.jsonl` keys are exactly
  `id`/`prompt`/`response`). Context is a possible second pass, not this
  calibration.

## 5. Double-rated subset and kappa

- **Fixed before the first label**: turns 1 and 6 of every dialogue (40 rows),
  plus turn 3 of the alphabetically first dialogue of each arc (10 rows) =
  **50 rows**, 2–3 per dialogue, all 10 arcs represented. The sorted-id list
  has sha256
  `6870e697005567d1488015a070559d65eef5e2bf80a41276f4929e7b72e84954`.
- Both raters score independently; no discussion before submission.
- **SIGNED P1-D4 2026-11-28**: point estimate of quadratic weighted Cohen's
  kappa **≥ 0.60**; the 95 % bootstrap CI, exact agreement and the confusion
  matrix are reported alongside but the CI is **not** gated (n = 50 makes it
  wide). A point estimate in [0.50, 0.60) is **inconclusive**, not a fail: it
  requires a second pass, not a re-labelled first pass.
- **SIGNED P1-D6a 2026-11-30 — adjudicator is rater 1.** Every disagreement
  of ≥ 2 points goes to the adjudicator (Глеб Г., who is also rater 1), who
  sees both labels and the transcript and sets the final label; 1-point
  disagreements are recorded as-is and the final label is the adjudicated
  one. Kappa is computed **before** adjudication. Consequence, recorded
  before the first label: final labels for |diff| ≥ 2 are
  **self-adjudicated** and are not independent evidence; the result doc must
  state this. A third-person adjudicator was the original design and remains
  the stronger option for a later packet.
- Single-rated turns keep rater 1's label; the double-rated subset is the only
  place where agreement is claimed.

## 6. Scoring tool

`scripts/eval/p1_score.py` — written and self-tested **15/15** on 2026-11-28,
registered in `docs/closure/PYTHON_SUPPLIER_ALLOWLIST.md` §1:

- reads the key and the two label files;
- validates ids, ranges (0–4) and completeness;
- prints per-class and per-dialogue counts, mean/median, exact agreement,
  weighted kappa + CI, and the adjudication list;
- refuses to print a kappa when the double-rated subset is < 50 or a rater is
  missing;
- never writes to the runtime or the capture DB.

## 7. Execution checklist

1. Owner signs the opens — **DONE 2026-11-28** for P1-D2/D2a/D3/D4/D5;
   **P1-D6 signed 2026-11-30** (rater 1 = Глеб Г., rater 2 = Иссак Н.,
   adjudicator = Глеб Г., i.e. rater 1; P1-D6a records the
   self-adjudication bias before the first label).
2. Freeze the tree; record HEAD and the binary sha256 (the driver does this
   itself in `meta.env`) — **DONE** for the capture (`b5c2ee9`, `63b62802…`,
   clean tree).
3. Capture B — **DONE 2026-11-28** (`p1-strict-20261128`): 200/200 turns,
   200/200 regime records, 0 hard-trigger Protocol B, 0 contour exits; packet
   `p1-packet-20261128` built with seed `20261128`.
4. Build the packet + key — **DONE 2026-11-28**; packet sha256 and seed
   recorded in §2; the key sha256 and the 50-row double subset are recorded in
   `P1_LABELS_PREREG_2026-11-28.md`.
5. Record the D6 names, then rater 1 and rater 2 score independently; no
   discussion.
6. Run `p1_score.py`; publish the result doc with kappa, CI and adjudications.
7. Non-claims: this calibrates a rater and a rubric; it does not pass the
   500-prompt gate, does not upgrade M6-FELT, and does not certify release.

## 8. Open decisions (summary)

| id | decision | status |
|---|---|---|
| P1-D1 | corpus | **SIGNED 2026-11-27: B (strict capture)** |
| P1-D2 | rubric | **SIGNED 2026-11-28: gestalt 0–4 only** |
| P1-D2a | anchor clarification | **SIGNED 2026-11-28: mechanical 1-vs-2 rule** |
| P1-D3 | pass threshold | **SIGNED 2026-11-28: ≥ 70 % ≥ 3 and ≤ 5 % ≤ 1** |
| P1-D4 | kappa gate | **SIGNED 2026-11-28: point ≥ 0.60, CI reported** |
| P1-D5 | context | **SIGNED 2026-11-28: pairs only** |
| P1-D6 | rater + adjudicator | **SIGNED 2026-11-30: rater 1 = Глеб Г., rater 2 = Иссак Н., adjudicator = Глеб Г. (rater 1)** |
| P1-D6a | adjudication independence | **SIGNED 2026-11-30: adjudicator is rater 1; self-adjudication bias recorded before the first label** |
