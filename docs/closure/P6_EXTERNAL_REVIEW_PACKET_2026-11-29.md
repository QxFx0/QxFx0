# P6 — external review packet: ADR-0054 and the Stage-1 exit (2026-11-29)

Status: **OPEN — awaiting a named human reviewer.** The agent prepared the
packet; the signature and its date cannot be produced by the agent. This
packet is not a release certificate and does not unblock the 500-prompt
gate or M6-FELT.

## 1. What is being reviewed

Two records:

1. **ADR-0054** — Stage-1 executable semantics: the frozen freedom-cluster
   scope, the preset exit criteria, the sunset clause, and the §6 gate that
   requires operator review before any Stage-1 artifact lands.
2. **The Stage-1 exit** — mechanical PASS and the human leg, as recorded in
   ADR-0055 and the calibration report. The question is whether the record
   supports the exit claim and its dates.

## 2. Materials

| # | path | what to read |
|---|---|---|
| 1 | `docs/adr/0054-stage-1-executable-semantics.md` | status/date (`:3–5`), exit criteria (`:82–93`), sunset (`:140–146`), quality gate (`:157–169`) |
| 2 | `docs/adr/0055-gated-cutover-ownership.md` | status/date (`:3–5`), the exit context (`:14–21`) |
| 3 | `docs/closure/CALIBRATION_REPORT.md:3415–3436` | human-leg packet, machine verdicts, operator verdict |
| 4 | `docs/closure/CALIBRATION_REPORT.md:2047–2060` | first mechanical exit measurement |
| 5 | `data/semantic_ir/human_leg_packet.jsonl` | the 20 novel items |
| 6 | `docs/closure/P6_PUBLICATION_DECISION_2026-11-29.md` | the P6 decisions this packet serves |

Git evidence for the process order: ADR commit `99e8cf5` is 2026-09-29
03:23 +0300; Stage-1 batch 1 commit `7cd09fd` is later the same day. The
reviewer is asked to confirm this order, not to re-litigate it.

## 3. The 20 human-leg items

| id | kind | query / subject |
|---|---|---|
| hl-01 | strict-chain | `(Apply relied-upon ((agent (Entity maya))))` |
| hl-02 | strict-chain | `(Apply betrayed ((agent (Entity maya))))` |
| hl-03 | refuted | `(Apply trustworthy ((agent (Entity leo))))` |
| hl-04 | refuted | `(Apply aware ((theme (Concept risk))))` |
| hl-05 | open-world | `(Apply praised ((agent (Entity maya))))` |
| hl-06 | open-world | `(Apply trustworthy ((agent (Entity maya))))` |
| hl-07 | fuel | `(Apply relied-upon ((agent (Entity maya))))` |
| hl-08 | unsupported | `(Apply flurble ((agent (Entity maya))))` |
| hl-09 | defeasible-fire | — |
| hl-10 | defeasible-blocked | — |
| hl-11 | duel | — |
| hl-12 | conflict | — |
| hl-13 | presupposition | — |
| hl-14 | composition | `(Apply return-due ((agent (Entity bor)) (theme (Concept bike))))` |
| hl-15 | composition | `(Apply owns ((agent (Entity bor)) (theme (Concept bike))))` |
| hl-16 | state | `(Apply holds ((agent (Entity bor)) (theme (Concept bike))))` |
| hl-17 | state | `(Apply owns ((agent (Entity bor)) (theme (Concept bike))))` |
| hl-18 | revision | `(Apply owns ((agent (Entity bor)) (theme (Concept bike))))` |
| hl-19 | status | — |
| hl-20 | status | — |

Recorded machine verdicts (`CALIBRATION_REPORT.md:3421–3429`):

| id | verdict |
|---|---|
| hl-01 | Entails |
| hl-02 | Unsupported |
| hl-03 | Refuted |
| hl-04 | Refuted [] (given-negation, empty proof — honest) |
| hl-05 | Unsupported |
| hl-06 | OpenWorld |
| hl-07 | FuelExhausted |
| hl-08 | Unsupported |
| hl-09 | fires |
| hl-10 | blocked |
| hl-11 | tie-kept |
| hl-12 | conflict found |
| hl-13 | held+missing |
| hl-14 | Entails |
| hl-15 | Unsupported (withheld leaves vocabulary) |
| hl-16 | Entails [] |
| hl-17 | OpenWorld |
| hl-18 | Entails [] post-revision |
| hl-19 | Grounded |
| hl-20 | Abstain |

Recorded operator verdict: **CONFIRMED** — coherent 20/20, zero
false-authority, no abstain cases needed (the packet inputs are all
well-formed; recorded as a coverage note).

## 4. Questions for the reviewer

1. Does the packet support **coherent 20/20**? If not, name the items.
2. Is there any **false-authority** case — a derived claim presented as a
   curated fact? Name it or state none.
3. Is the **abstain** coverage note honest (no abstain cases needed because
   the inputs are well-formed)?
4. Are the **dates** consistent: ADR-0054 accepted 2026-09-29, Stage-1
   exit 2026-10-07, ADR-0055 accepted 2026-10-07?
5. Any conflict of interest or missing material that blocks the review?

## 5. Reviewer record (to be filled by the human)

| field | value |
|---|---|
| reviewer name | |
| role / independence | |
| date (YYYY-MM-DD) | |
| verdict | confirm / confirm with notes / reject |
| notes | |
| signature | |

An unsigned packet is **not** a review. The date in this table is the only
date that may be used for the external-review record; do not back-date it
to the ADR or exit dates.

## 6. Non-claims

- This review does not certify a release, M6-FELT, M7, or the 500-prompt
  gate.
- It does not change runtime behaviour, thresholds, trace schema or wire
  keys.
- It does not decide the `brain_kb.jsonl` publication question; that
  decision is P6-D1 = A (private + manifest), recorded separately.
