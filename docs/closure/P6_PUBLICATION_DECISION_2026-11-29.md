# P6 — publication and closure decisions (DECIDED, 2026-11-29)

Status: **DECIDED 2026-11-29.** P6-D1 = A (keep the file private, commit a
manifest); P6-D2 = add the Stage-1 exit date to ADR-0054 §6; P6-D3 =
prepare the external-reviewer packet now. No runtime change.

## 1. `brain_kb.jsonl` — measured facts

| property | value |
|---|---|
| path | repo root `brain_kb.jsonl` |
| size | 44 158 109 bytes (42.1 MiB) |
| lines / parsed entries | 53 146 / 53 146 (0 parse errors) |
| sha256 | `68e6ca17bb5c371d88fb41d76eb2e15f4e58a8241c919c2ecb83f9c35b7cfd4d` |
| tracked by git | no (`git ls-files --error-unmatch` fails) |
| ignore rule | `.gitignore:119` — `brain_kb.jsonl` |
| mtime of installed copy | 2026-09-21 19:09 |

Layer census (all 53 146 entries):

| layer | entries |
|---|---|
| ontology | 17 425 |
| runtime | 13 233 |
| dialogue | 8 342 |
| policy | 7 470 |
| dialog_moves | 6 006 |
| metaphor | 343 |
| human_signals | 309 |
| identity | 18 |

The substrate loader admits only
`ontology`, `dialogue`, `metaphor`, `dialog_moves`, `human_signals`
(`src/QxFx0/Semantic/Network/Substrate.hs:84`), and only entries with
≥ 2 philosophical triggers (`:140–143`). That subset is **32 425 entries,
25.6 MiB** of the 42.1 MiB.

Provenance fields inside the file (not in the repo): `source_file`,
`source_kind`, `usage`, `truth_mode`, `style`, `domain`. The largest
`source_file` prefixes are `знания.txt` (22 053), `brain/` (13 759),
`haskell.txt` (8 146), `datalog.txt` (2 200), `haskell_sql_bridge.txt`
(1 980), `sql.txt` (1 980). **None of these source files is in the
repository** (`ls` and `git ls-files` both find nothing), so the KB is an
external artifact whose upstream sources are not part of this tree.

`source_kind` census: `research_format` 21 435, `curated` 14 342, `txt`
11 814, empty 3 028, `jsonl` 1 909, `research_synthesis` 420,
`research_import` 198.

A simple regex scan found **0 e-mail addresses, 0 phone numbers and 0 URLs**
in the serialized entries. This is a hygiene signal, not a content audit:
the file is 42 MiB of prose and has not been read line by line.

Runtime contract (verified):

- `loadBrainKB` returns `[]` on a missing/unreadable file
  (`src/QxFx0/Semantic/Network/Substrate.hs:91–105`).
- Bootstrap logs a WARN on 0 entries and an INFO with the count otherwise
  (`src/QxFx0/Runtime/Session/Bootstrap.hs:731–742`).
- On a fresh clone the substrate layer is therefore empty and only the
  explicit corpus layer routes spreading activation — the capability loss
  is logged, not silent (`docs/operations/BRAIN_KB_PROVENANCE.md:17–21`).

Provenance record: the file was recovered 2026-09-21 from four identical
44 MB copies in sibling workdirs on the same machine
(`docs/operations/BRAIN_KB_PROVENANCE.md:25–32`). The upstream origin,
authorship and license are **not documented**.

## 2. Options

| id | option | what it costs | main risk |
|---|---|---|---|
| A | **Keep the file private; commit a manifest** (sha256, size, line count, layer census, loader contract) and keep the restore procedure | small docs change | fresh clones still lose the substrate; the manifest makes the loss verifiable |
| B | **Publish the raw file** in the repository | +42.1 MiB tracked | license/ownership unknown; upstream source files absent; no content audit |
| C | **Publish only the substrate-layer subset** (32 425 entries, 25.6 MiB) | +25.6 MiB tracked | same license/ownership question; still no content audit |
| D | **Rebuild from a licensed source** | new curation effort | cleanest long-term; blocks the substrate until a source exists |

**Recommendation: A now, D as the long-term path.** B and C should not be
taken before a human/legal determination of ownership and license and a
content review; neither can be produced by the agent. A manifest is
compatible with B/C/D later and does not pretend the file is part of the
source tree.

## 3. ADR-0054 — record check

| fact | evidence |
|---|---|
| Status `Accepted`, Date `2026-09-29`, `Accepted-By: operator review (2026-09-29)` | `docs/adr/0054-stage-1-executable-semantics.md:3–5` |
| §6 requires the operator review to flip `Proposed` → `Accepted` **before** any Stage-1 artifact lands | `:157–169` |
| ADR commit `99e8cf5` is 2026-09-29 03:23 +0300; Stage-1 batch 1 commit `7cd09fd` is later the same day | `git show -s --format=%ad 99e8cf5`; `git log --reverse -- src/QxFx0/Semantic/IR*` |
| Stage-1 exit: mechanical PASS + human leg CONFIRMED 20/20 | `docs/closure/CALIBRATION_REPORT.md:3415–3436` |
| The exit is recorded in ADR-0055 (Date 2026-10-07) | `docs/adr/0055-gated-cutover-ownership.md:3–5`, `:14–21` |

Finding: the acceptance date and the process order are internally
consistent at commit level. The one date **not** carried into ADR-0054 is
the Stage-1 exit date; it lives only in ADR-0055 and the calibration
report. Proposed one-line repair: add
«Stage-1 exit recorded in ADR-0055 (2026-10-07)» to ADR-0054 §6 — status
stays `Accepted`, no re-dating, no behaviour claim.

If P6 means a **fresh external review** of ADR-0054 rather than the
existing operator review, then the date is whatever that reviewer signs;
the agent can prepare the packet but cannot set the date.

## 4. External reviewer (P6-C)

The reviewer is a human. Materials the review needs:

1. `docs/adr/0054-stage-1-executable-semantics.md` (scope, exit criteria,
   sunset clause, §6 gate).
2. `docs/adr/0055-gated-cutover-ownership.md` (the cutover the exit made
   writable).
3. `docs/closure/CALIBRATION_REPORT.md:3415–3436` (human leg, 20/20,
   operator verdict).
4. `data/semantic_ir/human_leg_packet.jsonl` (20 novel items).
5. The mechanical exit numbers: strict 17/17, defeasible 12/12,
   conflicts 6/6, presuppositions 6/6, scenarios 40/40
   (`CALIBRATION_REPORT.md:2047–2060`).

What the reviewer is asked to confirm: the 20/20 verdict, zero
false-authority, and the acceptance/exit dates. What cannot be delegated:
the signature and its date.

## 5. Decisions (signed 2026-11-29)

| id | decision | verdict |
|---|---|---|
| P6-D1 | `brain_kb.jsonl` | **A — keep private, commit a manifest**; publication B/C deferred until ownership/license and a content review; D remains the long-term path |
| P6-D2 | ADR-0054 record | **add the exit-date line** to §6 (2026-10-07, recorded in ADR-0055); acceptance date 2026-09-29 unchanged |
| P6-D3 | reviewer packet | **draft it now**; the reviewer's name and signature date stay open |

## 6. Implementation in this change set

- `docs/operations/brain_kb_manifest.json` — size, lines, sha256, layer and
  source census, substrate subset, loader contract.
- `docs/operations/brain_kb.sha256` — `sha256sum -c`-verifiable identity.
- `docs/operations/BRAIN_KB_PROVENANCE.md` — status, identity-manifest
  section, restore step 4.
- `docs/adr/0054-stage-1-executable-semantics.md` §6 — the exit-date line.
- `docs/closure/P6_EXTERNAL_REVIEW_PACKET_2026-11-29.md` — the packet.
- `AGENTS.md` — one P6 bullet.

No item in this memo changes runtime behaviour, thresholds, trace schema or
wire keys.
