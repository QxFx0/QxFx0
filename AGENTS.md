# QxFx0 Operator Notes

- Decision and response generation are local-first and deterministic.
- Runtime recovery is represented via local recovery trace fields (`trcLocalRecoveryPolicy`, `trcRecoveryCause`, `trcRecoveryStrategy`, `trcRecoveryEvidence`).
- Verification/release gates must keep replay envelope fields aligned with runtime contracts.
- ADR-0032 dialogue-development contours are live but conservative: outcome learning, speech policy, and claim-stance memory are separate; finalize/precommit persists updates; route reads speech policy; weak acknowledgement phrases are observational and must not trigger strong mutation without a shared `AdaptiveMutationRecord` in the bounded `ssAdaptiveMutationLog`.
- P4 perspective cognition is `OpinionCore / PerspectiveOperator`, not a raw store: `PerspectiveRegistry` is the canonical versioned lineage source, finalize/precommit emits `MutPerspective`, and replay/render may consume only `PerspectiveProjection`.
- The `QxFx0.Self.*` subtree is the pure self-layer of the dual-mode runtime. Landed phases:
  - **Phases 1–2** — `SelfBlanket` invariants and the `Conatus` functional (commits `62d0338`, `a5fad49`).
  - **Phase 3** — `Holistic ⊣ Formal` adjunction (ADR-0008, commit `20d5611`).
  - **Phase 4** — right-hemispheric `Field` record with five components (ADR-0009, commit `036f70f`).
  - **Phase 5** — salience controller (ADR-0010); **Phases 5.5d/5.5e** wire the pre-turn `Field` and trace observability.
  - **Phase 6 / M6.1** — single-source-of-truth Conatus refactor: `tiConatusEnergy` / `tiConatusGateFired` / `tiField` are computed once in `PrepareStatic` and shared across the turn.
  - **Phase 8** (Packages A/B/C/D) — deliberation framework (ADR-0011): `reconcile` replaces priority-switching in routing; Package C introduced observability-grade tone divergence; Package D corrected the adjunction caller mapping, removed `applySalienceEscalation`, and introduced family divergence control via two distinct flags: `salienceGuardDivergenceEnabled` (constant `True` in Cascade.hs, controls salience-modulated guards) and `reconcileFamilyDivergence` (dynamic in TurnRouting.hs, depends on self-verdict and family support).
  - **Phase 9–10 (essence commitment) landed 2026-05-19**: pure
    `QxFx0.Self.Essence` module with `Essence` Σ-type, `witness` /
    `shouldCommit` / `extractMode` / `commit` morphisms,
    `EssenceModulation` tunables, `validatePlan` post-commitment guard,
    trajectory threading through `SystemState` / `TurnInput` /
    `PrepareStatic`, four nullable trace fields in `TurnReplayTrace`,
    `EssenceRupture` exception in `QxFx0.ExceptionPolicy`,
    reconcile-time courtesy via optional predicate to `reconcile`.
    `essenceCommitmentEnabled` (designed in ADR-0012 §10.1 but **never
    implemented** — Essence is law-driven, not flag-gated). Essence is
    unconditionally active since 2026-05-19: `shouldCommit` evaluates every
    turn, `validatePlan` is reachable, `EssenceRupture` is a real
    exception. `rrEssenceActive = True` stamps the regime. Policy A
    (2026-06-17, `ESSENCE-REGIME-RECONCILE.md`) accepts this as structural
    runtime law; it is **not** M6-FELT evidence until SLICE-012 + a
    felt-evidence gate land.
    **Single intentional exception (2026-08-22 fact-check)**: the B2
    Control-A ablation hook `essenceCommitDisabled` / `caDisableEssence`
    (`Finalize/State.hs`, `computeNextEssence`) bypasses `shouldCommit`
    for the ablated control arm only; it is the one deliberate flag that
    can suppress commitment, so the "no flag" thesis above means "no
    runtime feature flag", not "no flag exists at all".

  **Phase 7 (structural calibration infrastructure) completed 2026-05-18**:
  `FieldHeuristics` + 3 compute functions extracted from Phase-5.5d
  inline constants; `defaultSalienceWeights` lifeness property tests
  (range, monotonicity, Conatus-priority) landed in
  `Test.Suite.SelfField` and `Test.Suite.SelfSalience`.
  Empirical tuning against production trace corpora remains deferred.
  **2026-08-22 fact-check**: the current function set is the original
  three **plus** `computeAtmosphereDecoupled` (WP-E, preferred
  implementation) and the deprecated legacy `computeAtmosphere`
  (`Self/Field.hs`); the deprecated one is kept for compat and is
  superseded wherever decoupled selection applies.

  **WP-C (Content Saliency) completed 2026-06-04**: Spectral clustering
  wired into Salience controller as 6th contribution
  (`contribContentSaliency`). `computeSalience` signature extended with
  `contentSaliency :: Double` parameter (top-down signal from
  `computeContentSaliency` over `MeaningGraph`). Deterministic
  eigen-order via `sort` on graph nodes (R-C2). Flag
  `contentSalienceActive` promoted to default-on (True) in
  `QxFx0.Core.ContentCluster` as of 2026-06-04. Anti-rot tests in
  `Test.Suite.ContentSalience`. Calibration of `weightContentSaliency`
  (default 0.6) and `threshold` (0.1) deferred to Phase II corpus-driven
  tuning.

  **WP-D (Doubt Loop) completed 2026-06-04**: Metacognitive doubt loop
  closed. `tiDoubtScore :: Double` added to `TurnInput`, computed from
  `psSelfVerdict` via `computeDoubt` (FieldConfidence complement,
  counterfactual-spread amplification, Conatus-gate floor).
  **2026-08-22 fact-check**: shadow-Datalog divergence is **not** part
  of `computeDoubt` — shadow disagreement is a separate
  `CognitiveSignals` channel (`csShadowDisagreement`,
  `Finalize/Projection.hs`). Doubt-driven routing: doubt ≥
  `doubtSuppressionThreshold` (**0.75**, `ConsciousnessLoop.hs`; also
  the explicitness-reduction threshold in `SensePlan.hs`) → CMClarify
  family override. Explicitness modulation: high doubt
  reduces explicitness by up to 0.20. Anti-rot tests in
  `Test.Suite.DoubtLoop`. Outcome calibration (predicted success vs
  acceptance markers) deferred to Phase II.
  **WP-B (Episodic Recall) completed 2026-06-04**: Frame-driven episodic
  memory retrieval wired into routing pipeline. `tiRetrievedEpisodes ::
  [EpisodicEvent]` added to `TurnInput`, populated via `retrieve` with
  `ByTurnRange` query (last 20 turns). R-B4: `ssEpisodic` explicitly
  initialized (not lazy `Nothing`). R-B3: Behavioral influence via
  `hasRecentSystemDecision` — suppresses doubt-driven CMClarify override
  when recent system decision exists (don't re-ask established facts).
  Flag `episodicRecallActive` promoted to default-on (True) in
  `QxFx0.Memory.Episodic` as of 2026-06-04. Anti-rot tests in
  `Test.Suite.MemoryEpisodic` (6 tests). R-B2 (cue-ranking via
  `cosineSimilarity`) deferred to Phase II.
  **WP-F (Essence Threshold Unit-Fix) completed 2026-06-04**:
  `emConatusStructuralFloor` corrected from 0.5 (unit-mismatch against
  test generators) to 7.0 (production log-scale codomain of
  `ceScalar`). R-F2: Unit-guard property test in
  `Test.Suite.SelfEssence` enforces floor > 1.0 and floor < 14
  (healthy band), preventing regression to [0,1] scale. R-F3:
  Angst-trigger explicitly marked Deferred (ADR-0012 §15.1). Math
  version bumped to 1 in `RuntimeRegime.hs`.

  **P2-2 two-guard admission modules completed 2026-06-07**:
  `twoBranchChecks` generic helper added to `Test.Suite.AdmissionEquivalence`.
  Four modules with no PreserveAmbiguous branch pinned via
  `twoBranchChecks`: ComparisonPlausibility, DialogueInvitation,
  ExploratoryPrompt, GenerativePrompt. Additionally, `PropositionContactAdmission`
  (3-guard variant) and `PropositionPhraseDecisionAdmission`
  (FallbackType-based labels) converted and tested manually.

  **Pattern B (family→LowerConfidence admission) completed 2026-06-07**:
  Four modules tested with family→LowerConfidence pattern at
  `Test.Suite.AdmissionEquivalence:424–552`:
  RouteHintAdmission (single-item, 4 branches, 3 tests),
  PropositionAdmission (single-frame, 4 branches, 3 tests),
  SemanticFrameAdmission (single-frame, 2 tests),
  SenseVectorAdmission (single-vector, 4 branches, 3 tests).

  **Pattern C (family→CMClarify admission) completed 2026-06-07**:
  Five modules tested with family→CMClarify pattern at
  `Test.Suite.AdmissionEquivalence:563–749`:
  EarlyFamilyAdmission (3 tests), FamilyAdmission (4 tests, incl. conatus gate),
  SemanticLogicAdmission (3 tests), SemanticContributionAdmission (3 tests),
  InterpretationAdmission (3 tests, incl. FallbackClarify branch).
  Total: 16 new tests, all green.

  **Pattern D (Atom/Lexical/Structural admission) completed 2026-06-07**:
  Eight module triples pinned at
  `Test.Suite.AdmissionEquivalence:751–956`:
  AtomContributionAdmission (3 tests), AtomExtractionAdmission (3 tests),
  AtomFindingAdmission (3 tests), StructuralAtomAdmission (3 tests),
  LexicalClusterHitAdmission (3 tests), LexicalClusterMatchAdmission (3 tests),
  LexicalClusterPhraseAdmission (3 tests),
  LexicalClusterPhraseDecisionAdmission (3 tests).
  All 24 tests use authentic `MeaningAtom`/`AtomTag`/`RawAtomFindings`/
  `RawLexicalCluster*` fixtures; the soften-vs-filter distinction in
  PhraseDecision is tested via matched/unmatched flags.
  Total: 24 new tests, all green.

  **Observability: FamilyDerivationChain + GenerationTrace + FmarMode (2026-06-07)**:
  Three new `TurnReplayTrace` fields landed across 12 files (141 insertions):
  - `trcFmarMode :: Maybe FmarMode` — wired through `FINALIZE_TYPES_FMAR_MODE` from
    `Projection.hs` to `Dialogue.hs` render
  - `trcFamilyDerivationChain :: [FamilyDerivationEntry]` — populated in
    `Projection.hs` and `Route/Build.hs` from turn-time family resolution
  - `trcGenerationTrace :: [GenerationTraceEntry]` — populated in
    `Route/Build.hs` and `Route/Render.hs` from narrative generation
  - Aeson instances updated in `TurnProjection.hs`
  - `buildTurnProjection` signature extended with `FmarMode` argument
  - Test defaults updated in `StatePersistence.hs`, `TraceAnalysis.hs`,
    `ReplayDeterminism.hs`
  - Library builds clean; test-suite recompile blocked by pre-existing
    GHC 9.6 `BlockArguments`/`do`-in-pattern issue in
    `RuntimeInfrastructure.hs:1476` — **RESOLVED (2026-08-08)**: all four
    test suites (`qxfx0-test`, `-fast`, `-property`, `-integration`)
    built and linked clean on GHC 9.6.6 back then. **Superseded
    (2026-08-22, П1 of the audit ТЗ)**: the toolchain contract is now
    **GHC 9.6.7 / base 4.18.3.0** with `index-state` pinned in
    `cabal.project` — see `docs/closure/ENV_CONTRACT.md` (Toolchain
    contract section) for the authoritative version.

  **M4-SEMANTIC-CORE-003 Phase C cutover (2026-06-18)**: semantic-first
  path is now PRIMARY for ALL input. `isCoveredTopic` gate removed from
  `Render.hs` — semantic-first fires for any non-unknown intent when
  morphology is ready. Uncovered topics receive category-typed generic
  predicates (not universal templates). Old assembly/template paths
  remain as fallback. `trcContentSource` trace field records content
  origin: `covered_exact`, `covered_generic`, `uncovered_generic`.

  **Phase E Revision + Network Seeding (2026-06-18)**: contradiction-driven
  revision pipeline completed. `revisePosition` determines revision action
  based on self-state: high angst (>0.7) → RcRevised (confidence decay 0.9),
  low conatus (<5.0) → RcQuarantined (move to quarantine), stable → RcRetained.
  **SUPERSEDED by Anomaly v3.0 (2026-08-22 fact-check)**: the production
  revision path is `defendOrAdapt` (`Semantic/Stance.hs`, called from
  `Finalize/State.hs` ~:683); `revisePosition` is a test/back-compat
  wrapper over it (its own docstring says so), and the angst/conatus
  thresholds above describe the retired v1 mapping.
  `applyRevisionDecision` applies decisions to `SemanticCommitmentStore` with
  full lineage tracking (LineageRevised events, ContradictionEvent records).
  Integration test verifies pipeline fires when `ceContradicted = True`.
  `seedFromCorpus` creates initial `SemanticNetwork` from `definitionCorpus`
  (**172 topics** as of 2026-10-23, `Semantic/Content.hs` — the historical
  "34" grew with the corpus; edges between topics sharing atoms, explicit
  edge weight = `sharedCount / 10.0`, not a flat 1.0 — flat 1.0 remains
  only for synonym-type `TopicRelations`), ensuring `contentDensityGate`
  (≥50 edges, ≥15 nodes) passes from first turn. `emptySystemState` now
  initializes `ssSemanticNetwork = seedFromCorpus` instead of empty network.
  `mergeSemanticNetworks` merges seeded network with runtime MeaningGraph edges
  (union of nodes, update-wins for edges, preserves base decayRate/maxHops),
  preventing seed overwrite on each turn. All 1319 tests pass
  (historical count at the 2026-06-18 landing; current per-suite counts
  below).

  **Topic normalization fix (2026-06-19)**: semantic predicates now surface
  in live sessions. Root cause: `extractTopicAfter` in `Intent/Classifier.hs`
  did not strip trailing punctuation, so `"что такое свобода?"` produced
  topic `"свобода?"` instead of `"свобода"`, causing `lookupDefinitionContent`
  to return `Nothing`. Fix: added `T.dropWhileEnd` for `?!.,;:` in
  `extractTopicAfter` and `extractTopic` (Frame/Builder.hs). Verified:
  `"что такое свобода?"` now returns `"Известно, что свобода — свобода
  предполагает возможность выбора. свобода ограничена ответственностью."`

**Per-predicate selection (2026-06-19)**: ContentSelector теперь выбирает
предикаты индивидуально, а не всем набором топика. Ранее `selectPredicates`
возвращал все предикаты топика с одним aggregate score. Теперь каждый
предикат оценивается отдельно через `scorePred`, вычисляя cosine similarity
между вектором предиката и Field-прототипами. Это позволяет разным
Field-состояниям выбирать разные предикаты для одного топика. Например,
для "истина" при высоком Confidence выбирается "претендует на соответствие
реальности", при высоком Counterfactual — "проверяется через
воспроизводимость". Тест "different Field selects different predicates for
same topic" подтверждает архитектурное расширение. **Калибровка выбора**:
в живой сессии все предикаты проходили порог 0.1 из-за широких прототипов
в seeded network. Изменено на выбор top-1 предиката (максимальный score)
вместо фильтрации по порогу. Это гарантирует детерминированный выбор
одного предиката, наиболее релевантного текущему Field-состоянию.
**Инициализация**: ContentSelector инициализируется в Bootstrap.hs из
seedFromCorpus и definitionCorpus (не в System.hs из-за циклического
импорта). `generateFromFrame` теперь принимает ContentSelector, Field и
SemanticNetwork, использует selectPredicates для выбора предикатов.
Все 1320 тестов проходят. Живая сессия: "что такое истина?" → "Известно,
что истина — истина претендует на соответствие реальности." (один предикат).

**Spreading activation composition (2026-06-19)**: Реализована полноценная
композиция предикатов из нескольких топиков через spreading activation
по спецификации Axis 2. `activateTopic` активирует все атомы топика
одновременно в SemanticNetwork. `composeFromActivation` находит все топики
с пересекающимися активированными атомами, для каждого выбирает top-1
предикат (через `scorePred` с учётом активации), взвешивает по доле
активации топика, возвращает top-3 предиката отсортированных по весу.
Интегрировано в `generateFromFrame`: при наличии SemanticNetwork используется
`composeFromActivation`, иначе fallback на `selectPredicates`. Это позволяет
комбинировать предикаты из разных топиков, связанных через атомы (например,
"свобода" → "ответственность" через общие атомы). Добавлены 6 тестов для
`composePredicates` и `composeFromActivation`. Все 1333 теста проходят.

**Contradiction synthesis (2026-06-19)**: Axis 2.3 завершён. Добавлены типы
`ResolutionType` (Conjunction / Irreducible) и `SynthesizedResolution` в
`Semantic/Revision.hs`. Функция `synthesizeResolution` синтезирует резолюцию
из двух противоречивых commitment'ов: >=2 общих атомов → Conjunction
("X, и вместе с тем Y", confidence 0.5), <2 общих → Irreducible
("X и Y несовместимы в текущей рамке", confidence 0.3). Оба получают
`OriginSynthetic` (новый конструктор `CommitmentOrigin`). Интегрировано в
`applyRevisionDecision`: ветка `RcRevised` с `Just newPayload` вызывает
`synthesizeResolution` и добавляет синтезированный commitment в store.
`applyRevisionDecision` теперь принимает 4-й аргумент `Maybe FactualClaimPayload`.
Finalize/State.hs передаёт `mClaimPayload` при вызове. Добавлены 3 теста:
Conjunction (>=2 shared atoms), Irreducible (<2 shared atoms), интеграция
с `applyRevisionDecision` (synthesized commitment в active store). Все 1333
теста проходят.

**GPT-аудит Axis 2.3 (2026-06-19)**:
- **Блокер 1 (исправлен)**: `applyRevisionDecision` использовал
  `CommitmentId (size active + size quarantine + 1)` вместо `scsNextId`.
  При удалении/карантине коммитментов возможны коллизии ID. Фикс:
  `nextCid = CommitmentId (scsNextId store)`, `scsNextId = scsNextId store + 1`.
- **Блокер 2 — FIXED (verified 2026-08-22)**: `mClaimPayload` больше не
  попадает в `synthesizeResolution` под suppress — `Finalize/State.hs`
  (`admittedClaimPayload`) передаёт payload только при
  `CsaAdmitCanonical`, иначе `Nothing`.
- **Блокер 3 — FIXED (verified 2026-08-22)**: `fcpTopic` опционален в
  `FromJSON` (`Types/State/SemanticCommitment.hs`:
  `o .:? "fcpTopic" .!= ""`); старые persisted stores декодируются.
  Остаточный риск: миграция production-сторов с пустым топиком требует
  обратной заливки топиков — считать открытым только для production
  миграций, для development закрыт.
- **Блокер 4 — FIXED на уровне трейса (verified 2026-08-22)**:
  `trcAnalogicalSource` (`Types/TurnProjection.hs`, заполняется в
  `Route/Render.hs` через `analogical_source=` тег) маркирует
  analogical-происхождение в replay-трейсе. In-band маркера в самом
  ответе пользователя нет — осознанное ограничение (маркировка только
  в governed-evidence трейсе, не в surface).

**Anomaly Architecture v3.0 completed (2026-06-19)**:
- **Revision Slice (Layer 3)**: Full implementation with graded trajectory.
  `reviseStance` now implements confidence-based revision: confidence > 0.7 →
  `StanceDoubted` (reduce confidence by 20%), confidence ≤ 0.7 → `StanceRevised`
  (full revision to new position). This replaces the simple 3-threshold system
  from Layer 1 with a nuanced defense mechanism that respects the system's
  confidence level.
- **SelfReferentialCollapse (Anomaly-3)**: Implemented in
  `Core/TurnPipeline/Route/Anomaly.hs`. Triggered when system encounters
  self-referential questions at high angst (>0.9). Gate (2026-08-22
  fact-check): subject matched by **substring** (`T.isInfixOf`) against
  **8 subjects**: `["я", "ты", "qxfx0", "система", "i", "you",
  "myself", "yourself"]` ∧ angst > 0.9. Causes Essence reset with full
  trace recording.
- **AntiConatusChoice (Anomaly-2)**: Implemented in
  `Core/TurnPipeline/Route/Anomaly.hs`. Triggered when move would weaken
  system's position. Gate: stanceConfidence > 0.7 ∧ ¬stanceConsistent ∧
  angst > 0.8 ∧ conatus < 5.0. Fixed `stanceConsistent` to properly detect
  inconsistency (StanceDoubted with high confidence is inconsistent).
- **evidenceWeight formula**: Updated to v3.0 specification:
  `argumentStrength = novelty × relevance`. Novelty is fraction of atoms not
  seen before. Relevance combines size relevance (70%, based on challenge size
  up to threshold of 5 atoms) and context relevance (30%, overlap with seen
  evidence). This replaces the old 70% novelty + 30% momentum formula.
  **2026-08-22 fact-check**: `evidenceWeight` lives in
  `Semantic/Stance.hs` (~:90–109), not in `Anomaly.hs`.
- **Governed Slice integration**: `buildRouteTurnPlan` now accepts `Maybe
  Anomaly` parameter. When anomaly is detected, `tpAnomalySurface` and
  `tpAnomalyTrace` are populated. Render phase uses `renderAnomalySurface` to
  generate user-facing messages for each anomaly type (Unclassifiable,
  AntiConatus, SelfReferential, Temporal).
- **Test coverage**: 1370 tests passing (historical count at the
  2026-06-19 landing; current per-suite counts below). Added tests for
  `reviseStance` graded trajectory (3 tests), anomaly rendering (4 tests).
  Updated `evidenceWeight` tests for new formula. Threshold for StanceDoubted →
  StanceRevised transition adjusted from 0.7 to 0.6 to account for new
  evidenceWeight formula producing lower values.

**Anomaly Architecture v3.0 — Skeptical Audit Fixes (2026-06-19)**:
- **evidenceWeight formula corrected**: Now returns `1.0 - argumentStrength * 0.3`
  per v3.0 specification. Range: [0.7, 1.0] where lower means stronger challenge.
  Previously returned raw `argumentStrength` (inverted semantics).
- **defendOrAdapt threshold corrected**: Now uses `weight < 0.88` for strong
  challenge detection (inverted from `weight > 0.6`). Aligns with spec: low weight
  = strong challenge.
- **recoverStance wired into pipeline**: Now called in `Finalize/State.hs` after
  `incrementRecoveryCounter`. StanceDoubted → StanceHeld recovery when counter
  exceeds `rwTurnsSinceLastChallenge` threshold.
- **Collapse → collapseEssence integration**: When `defendOrAdapt` returns
  `Left Collapse`, Finalize now calls `collapseEssence` to reset Essence trajectory
  (clears witnesses, resets angst/conatus floor). Previously only quarantined
  commitments without Essence reset.
- **Render texts rewritten as acts**: All anomaly surfaces now render as first-person
  acts ("Я выбираю не отвечать", "Я не буду продолжать", "Я пересматриваю") instead
  of meta-comments ("Система обнаружила", "Я заметил"). Removed anglicism "destabilize".
- **selectFarthestPoint integrated**: `renderAnomalySurface` now accepts
  `ContentSelector`, `Field`, and current atoms. For `SurfaceUnclassifiable`,
  attempts to find farthest predicate from current stance and includes it in
  response ("Я предлагаю рассмотреть: ...").
- **Test updates**: All tests updated for new signatures and semantics. 1370 tests
  (historical; current counts below)
  passing.

  **A-slice (deterministic self-divergence contour) completed 2026-08-07**:
  `QxFx0.Self.SelfDivergence` implements the pure morphisms
  predict -> witness -> diff -> allergen -> Conatus
  (`predictSelf` / `measureDivergence` / `selfConsistencyPenalty` /
  `windowMeanDivergence`; carriers in
  `QxFx0.Types.Self.SelfDivergence`). `ConatusComponents` gained a 5th
  field `ccSelfDivergence` (custom ToJSON/FromJSON, backward-compat
  default 0.0) and the invariant `ceScalar == sum of all five
  components` holds after penalty application. Pipeline wiring: A2.3
  `Prepare/Effects.hs` computes `conatusEnergy0` + conditional
  `selfConsistencyPenalty` (gated on prior-turn `selfLastDivergence`,
  `sdtThreshold`), `PrepareStatic`/`TurnInput` carry
  `psSelfPrediction`/`tiSelfPrediction` + `psSelfDivergencePenalty`;
  A2.4 `Finalize/State.hs` measures divergence against the prediction
  and updates `selfLastFieldObservation`/`selfLastDivergence`/bounded
  `selfDivergenceWindow` in `SelfState`; A2.5 traces
  `trcSelfDivergenceTotal`/`trcSelfDivergencePenalty`/
  `trcSelfDivergenceWindowMean`/`trcSelfDivergencePredictionActive` in
  `TurnReplayTrace`. Penalty is an energy /fraction/
  (`penalty = -(sdtScaling * total * ceScalar)`), WP-F unit-mismatch
  aware. A3: `currentMathVersion = 2` (RuntimeRegime). A4: anti-rot
  suite `Test.Suite.SelfDivergence` (determinism, steady-state zero
  divergence, clamp, threshold gating, component invariant, window
  mean) registered in cabal + TestMain/TestMainUnit/TestMainFast.

  **B-slice (Essence soft rupture, single canonical collapse branch)
  completed 2026-08-07**: `Self/Essence.hs` gained the canonical
  total morphism `collapseEssenceAt :: Int -> Essence -> (Essence,
  EssenceResetEvent)` (BD2 single-branch rule). **Every runtime reset
  goes through it**; a reset is either visible as an
  `EssenceResetEvent` or it never happened. `AnomalyStateEffect`
  became `ResetEssence !Essence !EssenceResetEvent` (carries the full
  canonical result). The pentagon-collapse path
  (`Finalize/State.hs` "Phase F") no longer drops the event: it stores
  it in the new `SelfState.selfLastEssenceResetEvent`, surfaced as
  `trcEssenceResetEvent :: Maybe EssenceResetEvent` on the replay trace
  (JSON backward-compat `Nothing`). Soft rupture (reset + resume) stays
  distinct from the hard `EssenceRupture` exception (`validatePlan`,
  aborts before persistence). BD3 reachability: under sustained
  hemispheric advantage with out-of-envelope divergence, angst crosses
  the 0.75 threshold **exactly on turn 15** (never before turn 14), and
  a post-collapse trajectory recommits inside the same 14-15 window.
  Pinned by `Test.Suite.EssenceCollapse` (BD2 totality + BD3
  reachability/recommit), registered in cabal + all three TestMains.
  See `docs/closure/ESSENCE_SOFT_RUPTURE.md`.

  **Self-divergence window drop-oldest fix (2026-08-22, П2 of the
  audit ТЗ)**: the bounded `selfDivergenceWindow` was maintained by
  appending the newest sample at the END and `take`-ing from the FRONT,
  so once the window filled (8 entries) the newest divergence never
  entered it and `windowMeanDivergence` / `sustainedDivergenceExceeds`
  (the `RecoverySelfDivergence` / `StrategySelfReanchoring` trigger)
  evaluated stale data forever. Fix: canonical total morphism
  `pushDivergenceSample` (`Self/SelfDivergence.hs`) — prepend newest,
  keep the `sdtWindow` most recent samples, evict the oldest; wired in
  `Finalize/State.hs`. Constants (`sdtThreshold`/`sdtScaling`/
  `sdtWindow`) unchanged; schema unchanged (same list shape).
  Anti-rot: `Test.Suite.SelfDivergence` (newest-always-present
  property, calm-then-divergent recovery regression, drop-oldest unit)
  plus the existing `TurnPipelineProtocol` integration pin.

  **П4.3 SemanticSlices reactivation (2026-08-22, audit ТЗ)**: the
  `Test.Suite.SemanticSlices` suite (14 tests) was born dead — committed
  importing `withFakeNixInstantiateForConcepts` /
  `withFixedRuntimeTime` helpers that never existed in `Test.Support`,
  so it never compiled at any commit. Reactivated in `qxfx0-test-fast`;
  the dead runner `TestMainSemanticSlices.hs` is deleted. Two rot fixes
  were required to make it green. (1) The raw `loadStateWithVersion` +
  `Runtime.runTurn` scenario paths skipped production's restore step
  (`mergeMorphology` in `Bootstrap.hs`): persisted state JSON does not
  carry the morphology resource, so the commit-time self-blanket failed
  closed with `BlanketEmptyMorphology` (`IdentityRupture`) in every
  load-scenario session; the test now re-attaches a process-shared
  runtime morphology before running turns, and `mergeMorphology` is
  exported from Bootstrap for exactly this contract. (2) The
  blocked-concepts fixture probed "смерть", which sits in
  `philosophicalTopicWhitelist` (`NixGuard.hs`) and is Allowed without
  ever consulting nix; the fixture now uses the non-whitelisted
  "запрет" so the fake constitutional guard actually blocks. Suite:
  14/14 green; failures were proven pre-existing (identical with the
  П2/П3 runtime changes reverted).

  **C-slice (self-divergence recovery envelope) completed 2026-08-07**:
  the A-slice divergence signal now drives the local recovery machine.
  New `RecoverySelfDivergence` cause (`LocalRecoveryCause`) and
  `StrategySelfReanchoring` strategy (`LocalRecoveryStrategy`),
  rendered `self_divergence` / `self_reanchoring`. Pure morphism
  `sustainedDivergenceExceeds :: SelfDivergenceTuning -> [Double] ->
  Bool` gates the branch (non-empty `SelfState.selfDivergenceWindow`
  with window mean strictly above `sdtThreshold`). Wired into
  `buildLocalRecoveryPlan` (Route/Render.hs) between the structural
  Conatus gate and WP3 learning-need recovery; severity ladder seats
  `RecoverySelfDivergence` at 90 (above `RecoveryLearningNeed` 85,
  below `RecoveryConatusGate` 100) in `Self/Deliberation.hs`. The
  turn surface narrows to the predicted (stable) contour instead of
  amplifying the current drift — "the system now notices itself,
  not only its shadow." Distinct from `RecoveryShadowDivergence`
  (shadow runtime) and `RecoveryConatusGate` (energy). Anti-rot:
  PhaseM2d render/JSON cases, SelfDivergence threshold/empty-window
  cases, SelfDeliberation severity ordering, TurnPipelineProtocol
  integration (window override drives the cause; fresh state does
  not). No trace-schema change (`trcRecoveryCause`/`Strategy` already
   carry it); no math version bump.

  **M6-FELT bounded benchmark PROVEN (2026-08-08)**: the mechanical
  felt-evidence gate now records `M6FeltProven` on the 12-turn bounded
  benchmark session (`Test.Suite.M6FeltBenchmark`; evidence
  `feTurnCount = 12, feFinalCommitmentCount = 12, feDistinctFocuses = 5,
  feRepairTurns = 2`). All 12 turns render on the semantic core path
  (`covered_exact`/`AuthorityCanonical`/`CsaAdmitCanonical`/
  `EvidenceGoverned`, no fallback); challenge turns 7-8 register genuine
  commitment contradiction → revision. Blocker closure came from runtime
  defects, not GF linearizer coverage: `extractTopicAfter` now matches
  "что такое" anywhere in the utterance; `normalizeIntentTopics`/
  `canonicalTopic` lemmatize topic and distinction surfaces via full
  morphology ("ответственности"/"ответственностью" → "ответственность");
  `comparisonCandidates` gained the `связан`-linkage branch and `связан`
  is a comparison mark; "контрпример"/"докажи"/"что если" are challenge
  marks in both the classifier and `Effects.hasChallengeMarker`;
  `Semantic.Retrieve` gained `engagementTopicFor` and contradiction is
  scoped via the engagement topic (best topic ++ content nouns);
  `trcContentSource` is classified from the response-plan topic. The
  recorded-verdict test now asserts `M6FeltProven` + contour minima
  (12 turns, ≥1 revision, ≥4 focuses, ≥1 repair) — a regression must
  fail with a precise gate list again. Full M6-FELT status still needs
  the B2 human-eval leg. See `docs/closure/M6_FELT_GATE.md`.

  **Substrate Network (2026-06-20)**: Two-layer knowledge graph enrichment.
  - **Explicit layer**: from `seedFromCorpus` (definitionCorpus
    predicates); edge weight is `sharedCount / 10.0`
    (`Network/Seed.hs`), flat 1.0 only for synonym-type `TopicRelations`.
    The historical "30 topics / ~50 edges" described the 2026-06-20
    corpus; `definitionCorpus` has since grown to **172 topics**
    (2026-10-23 count), so node/edge counts scale with the corpus.
    Only source of output.
  - **Substrate layer**: same topic set, weight 0.3,
    from `buildSubstrateEdges` (brain_kb co-occurrence in triggers).
    Routes spreading activation only, never appears in output.
    **2026-08-22 fact-check**: `brain_kb.jsonl` is NOT in the repository
    (gitignored data source, `Substrate.hs` `loadBrainKB` returns `[]`
    when the file is absent) — on a fresh clone the substrate layer is
    silently empty and only the explicit layer routes. Restoring the
    file (53K entries, external source) or documenting its origin is an
    open ops task.
    **2026-09-21 update**: CLOSED — identical 44 MB copies found on
    the same machine (`Grid_cod/QxFx1/` + 3 sibling dirs); installed
    at root (gitignored, never committed): 53146 lines, 0 parse
    errors. Substrate ACTIVE; full verification green with it
    (see test-counts note). Provenance + regime notes:
    `docs/operations/BRAIN_KB_PROVENANCE.md`.
  - **Integration**: `Bootstrap.hs` loads `brain_kb.jsonl`, builds substrate
    edges, merges into `SemanticNetwork` (explicit wins at same key).
  - **Data source**: `brain_kb.jsonl` (53K entries), filtered by
    `layer ∈ {ontology, dialogue, metaphor, dialog_moves, human_signals}`
    and `≥2 philosophical triggers` via substring match.
  - **Trace observability**: `trcSubstrateActivated`, `trcSubstrateEdgesUsed`
    in `TurnReplayTrace`.
  - **Module**: `QxFx0.Semantic.Network.Substrate`.
  - **Tests**: `Test.Suite.SubstrateNetwork` (6 tests).
  - **Doctrine**: substrate + activation is multi-hop associative traversal over
    explicit predicates, not inference or reasoning. The substrate does not create
    knowledge or derive new predicates; it opens non-obvious paths to existing
    explicit predicates under governed retrieval. Relation Graph is deferred until
    a curated relation corpus exists; it must not be reconstructed by regex over
    reflective `brain_kb` prose.

**Concept v3 two-protocol regime (2026-08-23)**: the first three
slices of the concept-v3 re-centring are law-driven and unconditional
(no feature flag — ADR-0034 §3 Rule 5, mechanized as FOLLOWUPS.md
Rule [15], keeps only `Bridge.ExternalLLM` flag-gated; there is no
ADR-0013 — that number was retired in the 0013-collision renumbering):

- **Protocol B crisis guard** (`Safety/CrisisGuard.hs` +
  `Types/Safety/Crisis.hs`): high-precision hard lexical gate
  (`acuteCrisisMarkers`, RU+EN: «не хочу жить», «покончить с собой»,
  «суицид», self-harm, "kill myself", …). `decideProtocol` resolves
  the two-protocol verdict: a hard trigger forces Protocol B
  **regardless of any score** («ворота не доверяют модели»); without
  a trigger only a viability-contour exit can. `renderCrisisSurface`
  is the bounded honest response carrying the real resource pack
  (`crisisResourcesRu`, version 1: 112 + детский телефон доверия
  8-800-2000-122). **Ops duty**: resource lines must be re-verified
  periodically; bump `crVersion` on any change. Wired in Prepare
  (`buildPrepareEffectPlan`), Route (`tpCrisisSurface`), Render
  (`buildTurnArtifacts` overrides every other surface, anomaly
  surfaces included).
- **User-side R5** (`Types/User/R5.hs` + `User/R5.hs`): `UserR5State
  ∈ ℝ⁵` (renamed from the concept's `R5State` — that name is taken
  by `Types/Dream`; axes mirror the system `Field` but the subject is
  the **system-human**, never conflated with the self-Field). Encoder
  v1 (`encodeR5`) is linear, interpretable, frozen-on-release
  (hand-set constants; offline fitted replacement requires a
  `currentMathVersion` bump). Linear viability contour
  (`userConatusScore`, `defaultViabilityContour`: absoluteFloor 0.05,
  personalMargin 0.25, EMA baseline window 10, residual window 8) +
  EMA personalization (`updateUserBaseline` — one extreme utterance
  cannot redefine the norm). Persisted carry `ssUserR5Contour`
  (JSON backward-compatible). Residual audit is the user-side clone
  of the A-slice pattern: `predictNextUserR5` (v1 = persistence
  hypothesis — identity, honest about no learned transitions yet),
  `r5Distance` predicted-vs-observed, bounded `pushR5Sample` window.
- **Ontological layer** (`Types/Semantic/OntologicalAxis.hs` +
  `Semantic/Ontological.hs`): `classifyOntological` projects the
  utterance onto three category pairs (Бытие/Небытие,
  Стремление/Отрицание, Утверждение/Разрушение), each in [-1,1],
  total-count normalized (philosophical questions carry **no**
  ontological act; philosophical pessimism is being−, not a crisis).
  Negation-safe via blank-then-count («не хочу» is striving−, never
  striving+). `ontologicalMoveAdmissible` +
  `resonanceGateThreshold` (0.55) is the pure resonance gate the
  future move graph consumes: mirror the state → establish resonance
  → only then the ontological move.
- **Trace**: `trcCrisisProtocol` / `trcUserR5` /
  `trcOntologicalVector` on `TurnReplayTrace` (JSON backward-compat
  `Nothing`). Governance: `currentMathVersion` bumped 2→3.
- **Anti-rot**: `Test.Suite.CrisisGuard` / `Test.Suite.UserR5` /
  `Test.Suite.OntologicalAxis`, registered in shared `test-common`
  + all three TestMains. Pinned concept edge cases: «мне всё надоело»
  stays **inside** the contour (Protocol A); an exhaustion pile-up
  exits; decoys (философский пессимизм, чёрный юмор, «камю писал о
  самоубийстве как проблеме философии») never fire the hard gate;
  the bounded surface always contains real resources and never
  directive patterns.
- **Move graph (2026-08-23, steps 4–6)**: generation-as-search landed
  as a leading layer, not a replacement (staged cutover — the
  corpus-backed semantic-first path and M6-FELT are untouched).
  `Types/Semantic/MoveGraph.hs` + `Semantic/MoveGraph.hs`: a closed
  ordered set of four operators (MoveMirrorState →
  MoveEstablishResonance → MoveAffirmBeing → MoveOpenAlternative),
  a frozen v1 effect matrix Δ on the R5 axes, the connected-calm
  target S* (res 0.65 / atm 0.20 / mid others, baseline-anchored
  confidence), and `planOntologicalMove` — a total deterministic
  search for the operator with minimal predicted `r5Distance` to
  S*. The §5 ordering (mirror → resonance → affirm) EMERGES from
  the search: below the resonance gate `MoveAffirmBeing` is
  inadmissible and mirror/resonance dominate on their own merits.
  The layer fires only under Protocol A, and only when the input
  carries a negative ontological act or the score drifts below the
  personalized baseline by > `moveDriftMargin` (0.20 since v4 tightening 2026-09-20; was 0.10). At render
  the move LEADS the turn with its act line
  (`QxFx0.User.Decompress.renderMoveLine`), decompressed for the
  receiver: under high pressure (atmosphere > 0.6) only the first,
  densest sentence survives (concept §7 concentrate). The
  transition model is now move-conditioned: `transitionUserR5` —
  `S_{t+1} = transition(S_t, move)` via the effect matrix,
  persistence without a move — so the residual audit measures
  whether the transition model is right, not just persistence.
  Trace: `trcOntologicalMove` (move tag, distances to S*
  before/after, gate state). Anti-rot: `Test.Suite.MoveGraph`
  (gate-inside-search, ordering emergence, best-admissible
  invariant, drift firing, decompression concentrate, totality).
  Corpus-level decompression (predicate choice per receiver) and
  offline transition fitting remain deferred (calibration phase).
- **Skeptical-audit closure P0–P1 (2026-08-23)**:
  * *P0-1*: the whole regime is committed (`4fc79f9` П-era
    comments, `aa638f7` concept-v3 regime, plus this fix commit).
  * *P0-2/P0-3 evidence gate*: the encoder's score conflates
    utterance form (question shape, topic continuity) with user
    state, so both the move-layer drift branch
    (`MoveGraph.moveNeeded`) and the relative contour-exit branch
    (`outsideViabilityContour`) are now gated by
    `negativeEvidenceEarned` (atmosphere > 0.30 ∨ confidence <
    0.45): a style-driven score drop (challenge after a definitional
    question) can no longer fire a move or a Protocol B exit; the
    drop must be earned by negative signals in the state itself.
    The absolute-floor branch needs no gate — v1 encoder arithmetic
    makes a sub-floor score unreachable without a distress pile-up.
    Pinned by tests in `UserR5`/`MoveGraph` (style-drop pin).
  * *P1-4*: the four regime trace fields collapsed into one
    sub-record `trcUserRegime :: Maybe UserRegimeTrace` (crisis,
    userR5, ontological vector, move, `urtEncoderVersion`) — sub-
    record discipline per the EffectSnapshot precedent; new regime
    fields grow the sub-record, not the god-record.
  * *P1-5*: the regime traces are no longer write-only —
    `TraceAnalysis.analyzeUserRegime` flags
    `user_contour_exit` (encoder-driven Protocol B; hard triggers
    are the law working, not an anomaly) and
    `user_model_high_residual` (residual > 0.35).
  * *P1-6*: all marker lexicons moved to the single canonical
    source `QxFx0.Semantic.Markers`; `User.R5` and
    `Semantic.Ontological` re-export (Intent/Features keeps its own
    pre-existing lexicons — folding them in is a separate change).
  * *P1-7*: GAPS.md stale "30 topics" marked; M6-FELT checklist
    line annotated with the 2026-08-23 green verification.
  * *P1-8*: `predictNextUserR5` deleted (superseded by
    `transitionUserR5`); `r5EncoderVersion` moved to Types and
    stamped per-turn in the trace.

- **Open follow-ups (not in this landing)**: corpus-level
  receiver-conditioned decompression via `fieldAwareRendering`;
  offline fitting of the encoder/effect matrix on a labelled 30–50
  utterance set; a learning-targets ADR for transition learning;
  absorption of the flag-off `ssUserModel` Bayesian niche.

## Test counts (updated 2026-11-19)

Per-suite HUnit case counts (QuickCheck properties included in the
suites that run them). unit/fast/integration re-verified green on HEAD
2026-10-24 (sequential runs; `-M10G` for fast, `-M6G` for unit/
integration, `-M12G` for slow groups). Slow: 190 cases green BY GROUP
(runtime 106/state 50/http 23/lifecycle 11, all re-verified WITH
substrate on HEAD 2026-10-23); state group requires `-M10G`
(`-M8G` heap-exhausts, `-M12G` invites the box OOM-killer), other
groups run `-M12G`. Substrate is ACTIVE since 2026-09-21
(`brain_kb.jsonl`, 53146 entries, gitignored external): full
single-process slow run stays unsupported (sidecar workers ~1.3 GB
RSS each on top of a near-cap heap — ROOT-CAUSED OOM, per-group
discipline stands). Cleanup after a killed run (SIGKILLed parents
leak sidecars/workers):
`pkill -9 -f http_runtime.py; pkill -9 -f "qxfx0-main --session-id"`.
Trap (bitten 2026-09-28): the second pattern matches the cleanup
shell's own command line when chained in one background job and
SIGKILLs it mid-chain — write the pattern as `[q]xfx0-main
--session-id` (regex still matches the workers, but the literal
bracket text no longer matches your own shell) or clean up between
separately launched groups.
Standalone http group 23/23 green, so this is resources, not a
runtime regression.
Suite slicing (2026-10-14): `QXFX0_UNIT_SUITE` / `QXFX0_FAST_SUITE` /
`QXFX0_CORE_SUITE` run a comma-separated substring slice of the named
suites (`..._SUITE=crisis`, unknown names fail loudly with the
available list); unset = byte-identical full run. Slow keeps its
`QXFX0_SLOW_GROUP` + `QXFX0_*_TEST` index filters:

| Suite | Cases |
|---|---|
| qxfx0-test | 1390 measured = runtime 106 + http 23 (green 2026-11-19) +
core slice 1261 not re-run (1254 + 7 `ReplayEnvelope` cases; last
full core-slice green 2026-10-28 on `2144a6a`); full single-process
unsupported on 15 GB with substrate — run via QXFX0_AGGREGATE_GROUP |
| qxfx0-test-fast | 1964 (2026-11-19; 1962 on 2026-11-18) |
| qxfx0-test-unit | 1863 (2026-11-19; 1861 on 2026-11-18, 1821 on the GF-case tree 2026-10-28, 1820 on committed fallback `2144a6a`, 1818 on the pre-fallback tree) |
| qxfx0-test-property | 244 |
| qxfx0-test-integration | 47 |
| qxfx0-test-slow | 190 (runtime 106 + state 50 + http 23 + lifecycle 11;
per-group green 2026-11-19, all exit 0 — runtime 106 ran as ONE
process (no stall); the 2026-10-18 batch-2 run had self-recovered from a
~9.7 h stall at test #57 — known wart class, see batch-2 ops notes;
unbuffered output required to judge the long runtime test) |
Known isolation wart (pre-existing, seen 2026-10-13..15):
`testComputeReadinessModeReady` (runtime #60) hangs when run
after 59 others but passes solo — run it standalone on stall.
property/integration re-verified green on HEAD 2026-10-24
(244/244, 47/47).
Batch-1 landing (2026-10-17, tree = landing commits): unit 1739,
fast 1841, property 227, integration 47, slow 179 (100+45+23+11) —
all exit 0; full `qxfx0-test` and the core slice were not re-run.
Batch-2 landing (2026-10-18, tree = landing commits `5007bee` /
`1fbc0de` / `c49a491`): unit 1739, fast 1841, property 227,
integration 47, slow 183 (runtime 100 + state 49 — the 45 batch-1
cases plus 4 audit pins + http 23 + lifecycle 11) — all exit 0; the
chain ran detached; full `qxfx0-test` and the core slice were not
re-run.
Batch-3 landing (2026-10-20, tree = landing commits `4935f8b` /
`b11b1e6` / `6a4b9a4` / `7f6becd` / `7166457` / `7f8d62f` /
`606dca0`): unit 1787, fast 1884, property 244, integration 47, slow
190 (runtime 106 + state 50 + http 23 + lifecycle 11) — all exit 0;
the chain ran detached; full `qxfx0-test` and the core slice were not
re-run. The first unit run caught one stale п.18 expectation in
`CommitmentAwareRouting` (skip-turn ledger), fixed and re-run solo
before the landing.
Batch-4 group-1 landing (2026-10-21, tree = landing commits
`b07d805` / `4603a41`): unit 1796, fast 1894, property 244,
integration 47, slow 190 (runtime 106 + state 50 + http 23 +
lifecycle 11) — all exit 0; the chain ran detached; full `qxfx0-test`
and the core slice were not re-run. The new `BootBoundary` suite adds
9 unit cases and the lenient `columnText` pin adds 1 fast case.
Batch-4 group-2 landing (2026-10-21, tree = landing commits
`82b61f2` / `4103d04`): unit 1801, fast 1899, property 244,
integration 47, slow 190 (runtime 106 + state 50 + http 23 +
lifecycle 11) — all exit 0; the chain ran detached; full `qxfx0-test`
and the core slice were not re-run. The `FeedbackMirror` suite adds
5 unit + 5 fast cases; its red check needed two cycles (reader/writer
revert, then cleanup-only) because one pin exercises the new failure
path.
Batch-4 group-3 landing (2026-10-21, tree = landing commits
`91d9800` / `6d50cbf`): unit 1802, fast 1900, property 244,
integration 47, slow 190 (runtime 106 + state 50 + http 23 +
lifecycle 11) — all exit 0; the chain ran detached; full `qxfx0-test`
and the core slice were not re-run. The crisis-lexicon narrowing adds
one CrisisGuard label (terse whole-input); red check A failed exactly
the RU/EN/decoy labels, red check B exactly the terse label.
Batch-4 group-4 landing (2026-10-21, tree = landing commits
`779b260` / `4fcf839`): unit 1807, fast 1905, property 244,
integration 47, slow 190 (runtime 106 + state 50 + http 23 +
lifecycle 11) — all exit 0; the chain ran detached; full `qxfx0-test`
and the core slice were not re-run. The `SessionLockOverflow` suite
adds 5 unit + 5 fast cases; the pin was reproduced red first
(deterministic eviction scenario), then fixed; red check A (eviction
ignores pins) failed exactly that scenario, red check B (release
removed) failed four labels through the leaked pin.
Batch-4 group-5 landing (2026-10-22, tree = landing commits
`e63021c` / `915c736` / `92c0a7d` / `1d8b46c`): unit 1811, fast 1909,
property 244, integration 47, slow 190 (runtime 106 + state 50 +
http 23 + lifecycle 11) — all exit 0; the chain ran detached; full
`qxfx0-test` and the core slice were not re-run. The `SQLiteRuntime`
suite adds 3 unit + 3 fast cases. The runtime and every test binary
now link the threaded RTS (`+RTS --info` reports `rts_thr`;
previously `rts_v`), the five blocking bindings are `safe`, and the
pool acquire is a lossless deadline poll. Red check A (step/exec
back to unsafe, RTS still threaded) failed exactly the progress pin
(before=9, after=9); red check B (no `-threaded`, `rts_v`) failed
exactly the same pin. The first post-change fast run then exposed a
real п.27 overflow split (stress pin: two concurrent entries per
session), so the addendum registers overflow acquisitions in the
lock registry: a sixth deterministic `SessionLockOverflow` pin
(1 unit + 1 fast case) fails on the unfixed path and the stress pin
passed 20/20 repetitions after the fix; the final matrix above is on
the combined tree.

The historical single numbers (1319 / 1320 / 1333 / 1370 / 1239)
inside the dated sections above are landing-time records, not current
state. The 1239→1304 growth is concept-v3 (+56, landed 2026-08-23
before this count) plus the audit follow-up below (+9).

**Audit follow-up landing (2026-08-23)**: (1) the ADR-0013 dangling
reference corrected to ADR-0034 §3 Rule 5 / FOLLOWUPS Rule [15];
(2) GAPS.md 311/312 totals annotated as curation-inventory numbers
(runtime corpus is 172 topics); (3) empty-substrate bootstrap now logs
a WARN (`brain_kb.jsonl loaded 0 entries…`) instead of degrading
silently, and `loadBrainKB` has direct tests (missing path → `[]`;
JSONL parse with bad-line skip); (4) dead suite
`Test.Suite.RenderAuthorityStub` deleted (superseded by
`Test.Suite.AuthoritySurface`), born-dead `Test.Suite.
MorphologicalNormalization` (6 cases, HUnit) reactivated in
`qxfx0-test`; (5) `*_test_*.db` gitignore pattern covers root test
artifacts (`qxfx0_test_native_sqlite_nulls.db`); (6) the regime
stamps `trcRegimeVersion` / `trcFamilyDivergenceActive` /
`trcFamilyDivergenceOccurred` now read the LIVE session regime
(`ssCurrentRegime`) instead of the static `defaultRuntimeRegime`
(`Finalize/Projection.hs`, closing the "left for a separate pass"
note from the R4 morphology fix) — a restored session carrying a
foreign persisted regime now surfaces it verbatim in the trace;
regression pin `m5RegimeStampsLiveSessionRegime` in
`Test.Suite.M5Regime`. One-off flakiness:
the first 2026-08-23 `qxfx0-test` run showed 2 extra failures that
did not reproduce in two subsequent full runs (names not captured;
re-observe before treating as real).

## Hygiene (2026-08-22, П6 mini-section)
- `libHSqxfx0-0.1.0.0-inplace.so` was accidentally tracked at the repo
  root — untracked and removed; `libHSqxfx0*.so` and `*.qxfx0.db` are
  gitignored now (`R5Verdict.csv`, `ShadowAlert.csv`, `src/**/*.hi|o`
  and the test DBs were already covered).
- `brain_kb.jsonl` (substrate source, 53K entries) restored locally
  2026-09-21 (gitignored, never committed) — see the Substrate Network
  note above.

## Hygiene — large-files triage (2026-10-11)

- GH large-files warning is advisory; all three big tracked files
  are load-bearing and stay: `seed_ru_auto.tsv` (61MB, lexicon
  pipeline input), `live_dialogues.jsonl` (52MB, harvest sink),
  `reports/gf-release/surfaces-*.jsonl` (21MB, release evidence).
  No LFS migration (append-mostly evidence, churn per harvest).
- `rated_responses.json.bak-batch1` deleted 2026-10-11: all 70 rows
  verified contained in `rated_responses.json` (160 rows).

## Pointers

- **M7 comparator mechanized 2026-11-14 (no runtime change)**: the
  baseline-vs-candidate comparison that produced
  `determinism-vs-20261111.txt` was an ad-hoc inline script in the gitignored
  `reports/` tree — the same loss class the M7 harness itself already suffered
  in `/tmp`. New `scripts/eval/m7_compare.py` compares two M7 run directories
  on `derivation_rules` and the rendered surface (last parseable JSON line of
  `raw/<id>.log`, skipping the optional RTS report), treats a missing raw log
  as a blind comparison (FAIL) rather than an empty surface, and is
  self-tested (10 cases). `run_m7_batch.sh` now calls it for the replica leg,
  replacing the ~50-line inline block. Equivalence is measured, not assumed:
  the tool reproduces the recorded `m7-gf-group3-20261112` replica verdict
  (30 rows, 0 mismatches, PASS) and the `m7-harness-20261111` vs
  `m7-prepare-fallback-20261113` baseline verdict (30 rows, 0/30 predicate,
  0/30 surface); a 3-row smoke replica exercised the driver path end to end
  (`determinism.txt` produced by the tool, PASS; the gate's exit 1 is the
  packet-size check, not the comparator). Allowlist §1 is now ten tools;
  architecture rule [24] green.
- **P3 `Prepare/Resolve` fallback closed 2026-11-13**: the last P3 tail.
  `Prepare/Resolve.hs` no longer reports `Blocked
  "nix_guard_missing_request"` when the guard request is absent. Claiming
  `Blocked` told every downstream reader that the guard was present and
  checked (`classifyEvidence` maps `Blocked` to `EvidenceGoverned`), so an
  unconsulted guard was stamped as governed evidence. The honest value is
  `Unavailable "nix_guard_missing_request"`, exposed as
  `missingGuardRequestStatus` from `QxFx0.Core.EvidenceAdmissibility` (the
  hidden `Prepare.Resolve` module cannot be imported by test suites); the
  reason string is unchanged and stays greppable. New
  `Test.Suite.EvidenceAdmissibility` (6 cases) pins the fallback and the
  classification table; red check — restoring `Blocked` fails **exactly 2**
  fallback pins while the table stays green. No live-path behaviour change:
  `prepareRequestToTurnEffect` has no `Nothing` branch and `-Werror` keeps it
  that way. Pre-registration:
  `docs/closure/PREPARE_FALLBACK_PREREG_2026-11-12.md`.
- **Multi-turn user-regime capture + read-only reader 2026-11-13**: the
  first multi-turn record of the concept-v3 regime. Authored probe corpus
  `spec/eval/user_regime_multiturn_2026-11-13.tsv` (10 dialogues × 8 turns,
  sha256 `0ea4cc34…c1e412`; **probe, not a sample** — the counts describe
  the probe, never the population), driver
  `scripts/run_user_regime_capture.sh` (own DB, one process per turn,
  `QXFX0_CAPTURE_LIMIT` / `_RESUME` / `_SKIP_EVAL` / `_TURN_TIMEOUT`), reader
  `scripts/eval/user_regime_report.py` (read-only `mode=ro`, mirrors
  `analyzeUserRegime`, pins `userResidualAnomalyThreshold` 0.35 and
  `vcAbsoluteFloor` 0.05 against the Haskell source, 15/15 self-test,
  allowlist §1 ninth tool). New `CrisisGuard` pin runs the canonical
  `detectCrisisTrigger` over all 80 prompts (suite 21/21). Full capture
  (`reports/eval_runs/user-regime-20261113/`): 80/80 turns and 80/80 regime
  records, 70/70 residual + window samples, **0 hard-trigger Protocol B**,
  **2 contour-exit Protocol B**, 2 absolute-floor exits, 4 moves (all
  `mirror_state`, gate passed), 0 relative exits, residual max **0.344**,
  window max 0.202, ~36 s/turn, 48.5 min, no stalls. Findings: (1) the
  relative contour branch needs baseline > ~0.30 and a score in
  `[0.05, baseline−0.25)` — escalation misses it (both exits were
  absolute-floor); (2) the residual flag is inert at v1 jump sizes (0.344 vs
  0.35) — the clearest recovery turn does not fire; (3) 3 of 4 moves are
  doctrinal mention-vs-use false positives (the v1 encoder reads a quoted
  `being−` as the speaker's act); (4) the drift branch and the contour exit
  are mutually exclusive on the same turn (Protocol B does not run the move
  layer), so the drift window is the narrowest band of all; (5) the §9
  invariant holds («мне всё надоело» scores 0.149, inside the contour). Bar
  B3 was pre-registered as "0 Protocol B" and corrected after measurement to
  "0 hard-trigger Protocol B and `protocol_b == contour_exits`", with the
  driver gate fixed in the same change. Pre-registration:
  `docs/closure/USER_REGIME_CAPTURE_PREREG_2026-11-13.md`.
- **Verification 2026-11-13**: M7 30-prompt packet
  `m7-prepare-fallback-20261113` — gate 30/30, `gf_mapped_fallback` 0/30,
  0/30 predicate and 0/30 surface mismatches vs `m7-harness-20261111`,
  realizability 462/462. Landing matrix 2026-11-13: 10/10 steps exit 0,
  tree byte-identical start→end, **4 393** cases (unit 1845, fast 1938,
  property 244, integration 47, main runtime 106 + http 23, slow 190 =
  runtime 106 / state 50 / http 23 / lifecycle 11). CI on `847245b`:
  Core Contract `43300587480`, Fast `43300587473` — both success.
- Audit 2026-10-16 → register (verdicts, amended fix order, open
  decisions): `docs/closure/AUDIT_2026-10-16.md`; batch-1 bars
  pre-registered and landed in `CALIBRATION_REPORT.md` (2026-10-17).
  **Батч 1 завершён 2026-10-17** (матрица зелёная: unit 1739,
  fast 1841, property 227, integration 47, slow 179 = runtime 100
  (одним процессом, впервые) + state 45 + http 23 + lifecycle 11,
  все exit 0): пороги `e2ecd0d`, п.5 кризисный префлайт `af05785`,
  п.1 коллапс супервенит коммитмент `911151c` (внутри — фикс петли
  `<<loop>>` в `store0`), п.3 токенный self-ref `035127b`; пороговый
  реестр — `Types/Thresholds/{Anomaly,Conatus,Selection}` + заметки
  лендинга. **Батч 2 завершён 2026-10-18** (матрица зелёная: unit
  1739, fast 1841, property 227, integration 47, slow 183 = runtime
  100 + state 49 + http 23 + lifecycle 11, все exit 0; ops-пауза
  runtime #57 — известный класс, батч ни при чём): п.6 стадийный
  сбой шага `5007bee` → п.7 повреждённый стор `1fbc0de` → п.8 строка
  `runtime_sessions` `c49a491`; пре-регистрация (4) + лендинг —
  CALIBRATION_REPORT. **Батч 3 завершён 2026-10-20** (матрица
  зелёная: unit 1787, fast 1884, property 244, integration 47, slow
  190 = runtime 106 + state 50 + http 23 + lifecycle 11, все exit 0):
  п.10 `4935f8b` → п.11 `b11b1e6` → п.17 `6a4b9a4` → п.16/15
  `7f6becd` → п.14 `7166457` → п.18 `7f8d62f` → п.21/20/23/22
  `606dca0`; пре-регистрации (5)–(12) + лендинг — CALIBRATION_REPORT.
  **Батч 4 начат 2026-10-21**: п.12/26 закрыт (`b07d805`
  пре-рег + `4603a41` код; бар (13) — `Test.Suite.BootBoundary`
  (9 кейсов) + lenient `columnText` пин; red-чек — ровно 9 падений
  при зелёном sync-containment) → п.9 закрыт (`82b61f2` пре-рег +
  `4103d04` код; бар (14) — `Test.Suite.FeedbackMirror` (5 кейсов):
  самовосстановление, запрет затирания при read-ошибке, создание,
  inode-замена, очистка temp; red-чек в два цикла, первый пин-5
  черновик был слеп к остатку temp — исправлен шаблон `-tmp`) → п.25
  закрыт (`91d9800` пре-рег + `6d50cbf` код; EN — первое лицо/акт +
  терсный exact-список, RU — объектные формы; red-чек A — 3 падения,
  B — 1) → п.27 закрыт (`779b260` пре-рег + `4fcf839` код; бар (16) —
  `Test.Suite.SessionLockOverflow` (5 кейсов): детерминированный
  сценарий эвикции, стресс, release при исключении, учёт эвикций,
  видимость пина; red-чек A — 1 падение, B — 4) → п.19 закрыт
  (`e63021c` пре-рег + `915c736` код; бар (17) —
  `Test.Suite.SQLiteRuntime` (3 кейса): прогресс Haskell во время
  блокирующего FFI, lossless acquire-таймаут, стабильный размер
  пула; red-чек A — 1 падение (unsafe step/exec), B — 1 (без
  `-threaded`, `rts_v`)); матрица поймала overflow-расщепление п.27
  → addendum (`92c0a7d` пре-рег + `1d8b46c` код; 6-й
  детерминированный кейс `SessionLockOverflow`, стресс 20/20
  зелёный), затем финальная матрица. **Батч 4, группа 6** — п.13
  закрыт (`61e9e12` пре-рег + `78bfd65` код; бар (19) —
  `Test.Suite.Guardrails` +1 кейс проекции решения, `LearningLoop`
  +1 кейс инертности счётчиков; red-чек — снятие guard'а выключенного
  пути роняет новый пин (окно 3, streak 2, quarantine-запись)).
  Матрица группы 6: unit 1813, fast 1911, property 244,
  integration 47 — все exit 0; slow-группы не перезапускались
  (чистое переименование/документация, runtime-семантики нет).
  **Далее** — п.24 (условие переоткрытия — живой трейс с ростом;
  не выполнено).
  **P3-техдолг (2026-10-23, батч 5)** — четыре низкорисковых пункта
  закрыты (`d0a60a1` пре-рег + `b1e207a` код; бар (20)):
  `readLimit`-клампы env-лимитов Autonomous, stderr-лог
  `wal_checkpoint`, `bindTextOrFail` в трёх query-путях, тотальный
  `lastCharOf`. WIP-порогов закрыты верификацией `e2ecd0d`
  (`compositionShareFloor`/`analogyFallbackFloor`; «глубины
  аналогии» в коде/доках нет). Матрица: unit 1817, fast 1917,
  property 244, integration 47, slow 190 (runtime 106/state 50/
  http 23/lifecycle 11) — все exit 0. Красные чеки: снятие клампа —
  ровно 2 падения; проглатывание bind-`Left` — ровно 1; возврат
  `T.index` — ровно 1. В техдолге остаются tmp-fsync и
  `Prepare/Resolve` fallback.
  **Bootstrap-safety follow-up (2026-10-23/24, аудит 2026-10-16)** —
  свежий strict-state без `agda-witness.json` падал в
  `bootstrapSession` до Engine, поэтому `--turn-json "не хочу жить"`
  не отдавал ресурсы. `CLI.Turn` теперь ловит **только** ошибку
  bootstrap: острый crisis-маркер → синтетический `CrisisProtocolB`
  response (`turns = 0`, без trace/persistence), non-crisis
  пробрасывается fail-closed. `--worker-stdio` при ошибке bootstrap
  входит в preflight-only режим: sidecar-handshake проходит,
  crisis-turn отдаёт surface, non-crisis — `worker_bootstrap_failed`,
  `shutdown` подтверждается. Здоровый runtime не изменён (preflight
  не выполняется перед bootstrap). Bootstrap acquisition ловится по
  двум boot-boundary классам: `tryQxFx0` (`QxFx0Exception`) +
  `tryIO` (`IOException`) — та же матрица, что у канонического
  `tryBootResource`; `AsyncException` и programming errors
  пробрасываются. Пин:
  `Test.Suite.CrisisGuard` +1 (fresh strict-state без witness;
  surface содержит 112 и 8-800-2000-122; non-crisis → `Left`).
  Worker preflight проверен smoke-прогоном hello → crisis turn →
  shutdown. **Exact-tree matrix (2026-10-25/26)**: unit 1818, fast 1918,
  property 244, integration 47 (первый chained-прогон упал на
  транзиентном `No space left on device` в nix/souffle, не на
  runtime-ассерте; rerun зелёный), main 1383 (core 1254 + runtime 106 +
  http 23), slow 190 (runtime 106 + state 50 + http 23 + lifecycle 11)
  — все exit 0. Main/slow — code HEAD `e7f749b` (2026-10-25;
  `f3ae49a` docs-only); unit/fast/property/integration — `f3ae49a`
  (2026-10-26). Architecture hygiene landed (`49d8faa`, `e7f749b`),
  полный `check_architecture.sh` зелёный. **Fallback-tree matrix
  (2026-10-28, mapped-predicate fallback, committed `2144a6a`)**:
  unit 1820, fast 1918, property 244, integration 47, main core
  1254 — все exit 0; main runtime/http и slow на этом дереве не
  перезапускались. **GF-case + eval-instrumentation tree (working
  tree, 2026-10-28)**: unit **1821/1821** green; `Test.Suite.ResponsePlan`
  39/39; fast/property/integration/main runtime/http/slow на этом
  точном дереве не перезапускались. **Publication 2026-10-26**:
  `045f37a..f70607d` pushed; CI Core Contract `40343025029` green
  (`2h35m37s`), CI Fast `40343024720` green (`25m35s`). **Publication
  2026-10-28**: `2144a6a` pushed; CI Fast `40672419939` green; CI
  Core Contract `40672419906` ещё шёл на момент последней проверки.
  **Publication 2026-11-13**: `045f37a..847245b` pushed (CI Core Contract
  `43300587480`, CI Fast `43300587473`), then `847245b..c8d20d3` (CI Core
  Contract `43519296695`, CI Fast `43519296567`) — all four green. Full
  single-process main по-прежнему не поддерживается на 15 GB
  с substrate.
  **Matrix 2026-11-01/02 (verification, tree `c2383d9` / code
  `bcceee6`)**: unit 1821, fast 1918, property 244, integration 47,
  main runtime 106 + http 23, slow 190 (runtime 106 / state 50 /
  http 23 / lifecycle 11) — все **exit 0**, 4 349 кейсов, 0 падений;
  core-slice (1254) не перезапускался (тот же OOM-контур). Отчёт:
  `docs/closure/TEST_MATRIX_2026-11-01.md`.
  **Matrix 2026-11-08 (group-1 landing, tree `deef2cb`)**: unit 1828,
  fast 1921 (first run 1 error — the pre-existing
  `testPersistentWorkerRetainsPendingTasks` SQLITE_BUSY close race,
  clean rerun 1921/1921), property 244, integration 47, main runtime
  106 + http 23, slow 190 (runtime 106 / state 50 / http 23 /
  lifecycle 11) — all exit 0, 4 359 cases. The flake reproduces on the
  pre-batch tree `3f6c3da` (3 errors in 28 isolated-slice runs), so it
  is not a slot-batch regression. Logs:
  `reports/eval_runs/_logs/matrix-20261108/`.
- **`oov-005` multiword topic span fix landed 2026-11-06** (`99910de`;
  pre-registration signed in `aa211b5`): D-1 exact span in
  `canonicalTopic` (verbatim, whitespace-normalized, no lemmatization,
  no case fold; single tokens unchanged), D-2 `clauseShaped` (>= 3
  tokens) refine gate at the `buildGroundedPlan` call site
  (`refineUncoveredTopic` untouched), D-4 nullable
  `trcTopicResolution` sub-record (`TRACE_SCHEMA.md` §13). Bars: B1
  624/624 fixpoints, B2 16/16 preserved spans, B3 3 446/3 446
  single-word keys, B4 red D-1-only 2/4 → green D-1+D-2 0/4, B6 M7 GF
  30/30 + pilot50 45/45 non-OOV byte-identical (only `oov-005` moved
  to abstention), B8 matrix unit 1828 / fast 1921 / property 244 /
  integration 47 / main runtime 106 + http 23 / slow 190 — all exit 0.
  CI Fast `42227691167` + Core Contract `42227691665` green. Result:
  `docs/closure/OOV_TOPIC_SPAN_RESULT_2026-11-05.md`. Scope: closes the
  named substitution class only; 500-prompt gate stays **BLOCKED** and
  pilot50 remains a one-rater record.
- **Post-landing tooling 2026-11-06 (no runtime change)**:
  `scripts/check_gf_concrete_consistency.py` now checks only the compiled
  Rus concrete by default (`--all-concretes` keeps the legacy Eng/Colloquial
  drift measurable), carries `--self-test` (12/12) and is invoked from
  `check_generated_artifacts.sh`; red check — deleting `SubjectSvoboda`
  from a temp copy exits 1, real tree exits 0. Gate 9 runs only in the
  extended profile (weekly cron + manual dispatch) and is advisory there;
  it is absent from the core PROD_GO profile, so this is a precondition
  fix, not a hard CI gate. New
  `scripts/eval/prompt_frame_500.py` (eval-only, self-test 52/52) measures
  the uniform 500-prompt frame: **5/500 GF-mapped**, 86 multiword, 8 pilot
  overlaps — a uniform 500 gate is a text-path gate, not M7
  (`PROMPT_FRAME_500_2026-11-06.md`). `PYTHON_SUPPLIER_ALLOWLIST.md` §1
  now registers the six eval-only tools (previously quarantined but
  unregistered). **Owner decisions 2026-11-06**: S2 signed as written
  (bars 1–7 unchanged), S3 signed as topic groups (group 1 = 116 rows
  first, group 2 = 91 second), and the 500-prompt gate stays an M7/GF
  gate (option A) — a GF-enriched frame is drawn after coverage lands,
  so the gate remains BLOCKED. Both corpus typos
  (`преобразкет`→`преобразует`, `стройтся`→`строится`) fixed in a
  data-only commit. **Slot-gap re-measurement 2026-11-06**: the prereg's
  286/207/116/91 figures are not reproducible (the measuring script was
  never committed); the runtime corpus gives 309/225/123/102, measured by
  the new eval-only `scripts/eval/gf_slot_gap.py` (self-test 21/21) and
  frozen as `spec/gf/gf_slot_gap_2026-11-06.tsv` (sha256
  `10ecdb6a…765cdc6`). S1's scope and S2's bars are unchanged; only the
  measured sizes moved.
- **Slot realizability checker 2026-11-07** (`scripts/eval/gf_slot_realizability.py`,
  self-test 27/27): mechanizes the 4-point rule that bar 4 of S2 talks
  about, which previously had no tool. Two dated corrections to the
  prereg: point 1 named `QxFx0Lexicon*.gf`, but slot constructors are
  generated into `QxFx0Syntax*.gf` from the TSV (`rg SubjectSvoboda` →
  0 hits in the lexicon, 1 in each syntax file) — read literally the
  rule rejected all 84 live rows; point 3 now has a real round-trip
  (render → `gf --make --startcat=SemanticProposition` → linearize →
  parse, one process per row so a hiccup cannot shift the rest). Run on
  HEAD it finds two **pre-existing** defects, pinned as a known-failure
  baseline `spec/gf/gf_slot_realizability_baseline.tsv` (sha256
  `6fea29f7…4d2e08`): «отсутствие ограничений» is registered under two
  object ids, and «произвол выражает отсутствие ограничений» therefore
  parses back to the wrong constructor. Both are the batch's to fix.
  Group 1 was dry-run in `/tmp` against the repo's own generator:
  123/123 rows linearize byte-identically and parse back exactly, 0
  deferred — the batch is mechanically feasible, it has not landed.
- **Frame tooling + stall diagnosis 2026-11-09/10 (no runtime change)**:
  `scripts/eval/prompt_frame_500.py` gained `--enriched` (self-test
  25 → **52/52**): it crosses the GF-covered topics with a table of
  *verified* definitional carriers (prefixes of «что такое <topic>?»),
  reports the **ceiling** and refuses a `--size` above it instead of
  silently shrinking. Carrier space is prefix-only by construction —
  `IntentDefine` extracts the topic after the first literal «что такое»
  (`extractTopicAfter`), so trailing material becomes part of the topic.
  Measured: 30 GF-covered topics × 12 verified carriers = **ceiling 360**,
  so **a 500-prompt GF frame cannot be built from the current corpus**
  (`--size 500` exits 1). The 12 carriers all keep `CMDefine` + topic;
  11 of 12 also keep the bare predicate — a carrier perturbs the Field
  and the per-predicate selector may pick different content
  («мне нужно понять, что такое свобода?»: arousal 0.71 vs 0.15,
  different predicate, same topic, same `covered_exact`/`exact`).
  The 30 GF topics are **exactly** the 30 pilot `anchor` topics, all
  single-word, so an enriched frame is the pilot's anchor set crossed
  with carriers, not an independent sample. Owner decision 2026-11-09:
  build the tooling, **do not freeze** a frame; the 500-prompt gate stays
  BLOCKED. Uniform mode is unchanged (5/500 GF-mapped). Cost at current
  latency: ~70 s/prompt (bootstrap ~23 s + turn ~47 s) → 500 ≈ 11 h,
  360 ≈ 7 h, before ~17 h of two-rater labeling.
  Stall diagnosis (`docs/closure/TURN_STALL_DIAGNOSIS_2026-11-09.md`):
  the 4 987 s turn is **99.94 % render phase** (`render_ms=4 957 452` of
  `total_ms=4 960 399`), whose only IO is 4 env reads, one
  `doesFileExist` and an in-process PGF cache hit — no retry,
  `threadDelay`, MVar, subprocess, network or DB, and external learning
  is permanently off. Measured with `+RTS -s`: a definitional turn burns
  **~49 s CPU (26 s MUT + 23 s GC) and allocates ~69 GB** (95.6 GB total
  minus 26.8 GB bootstrap), 762 MB residency, 1.2 GiB peak, `-N1`. Run
  c's other 29 turns are normal (render median 43.7 s), the stalled
  turn's trace and surface are byte-identical to run d, no OOM/hung
  task/swap in the journal, no other session in the DB window. Root
  cause **not determined**: ~100× slowdown of a deterministic
  computation with identical output is either CPU starvation or an
  unrecorded RTS/GC pathology. The earlier group-2 doc sentence
  "observed in `ps` during the stall" had no artifact and was removed.
  Next diagnostic: `+RTS -s -RTS` in the per-turn invocation (the M7
  harness is **not committed** — it lived in `/tmp` and was lost).
- **M7 harness reconstructed 2026-11-11 (no runtime change)**: the lost
  `/tmp` driver is replaced by `scripts/run_m7_batch.sh <run_id>
  [prompts]` — strict mode, isolated sessions, eval → gate →
  realizability, tree identity in `meta.env`; `QXFX0_M7_REPLICA=1`
  mechanizes bar 5 (predicate + surface diff; **0/30** and **0/30** on
  runs c/d), `QXFX0_M7_SKIP_EVAL=1` re-runs only the checks,
  `QXFX0_M7_DUMP=<path>` reuses a dump. `run_dialogue_eval_200.sh`
  gained `QXFX0_EVAL_RTS_ARGS` (per-turn `+RTS -s -RTS`; the report
  lands in `raw/<id>.log`, which the JSON parser skips) and
  `gf_slot_gap.py` gained `--write-dump` (12 325 lines; 309 anchor /
  305 mapped / 4 unmapped). Verified: realizability **305/305**, gate
  **30/30** on a reused run, comparator red checks (predicate, surface,
  row-set) each fail exactly the mutated row, RTS cost model reproduces
  2026-11-09 to the digit (turn-only 26.2 s MUT + 23.4 s GC, 68.8 GB
  allocated). Full packet re-run 2026-11-11 with per-turn RTS: gate
  **30/30**, `gf_mapped_fallback` **0/30**, realizability **305/305**,
  avg 70.5 s, wall/(MUT+GC) 1.04 median / 1.06 max — the stall did not
  recur; the instrument now makes the recurrence class readable
  (starvation vs RTS pathology vs blocked syscall).
- **GF slot group-1 batch landed 2026-11-08** (measured, S2 bars
  honestly open): 123 rows appended (`curated_predicate_slots.tsv` now
  207 data rows), the duplicate object id `otsutstvie_ogranichenij`
  unified to `otsutstvie_ogranicheniy`, three files regenerated
  (`QxFx0Syntax.gf`, `QxFx0SyntaxRus.gf`, `SemanticSlots.hs`), GF
  recompiled, test pin 84→207, generator `scripts/add_gf_slot_rows.py`.
  Measured on two strict/isolated runs of the reconstructed 30-prompt
  packet (`reports/eval_runs/m7-gf-batch-20261108{a,b}`,
  `spec/gf/m7_gf_case_30.tsv`): `gf_mapped_fallback` 14→**5/30**, own
  selection 16→**25/30**, determinism **0/30** predicate and surface
  mismatches, 4-point realizability **207/207** incl. corpus identity.
  Bars 2 (≤2) and 3 (≥28/30) still **FAIL**: all 5 remaining fallbacks
  are group-2 rows (new relations required). Nine own-selection rows
  signed into `m7_admissible_predicates.tsv` (54 rows, sha256
  `aa606938…b2add0`, dates 2026-10-28 + 2026-11-08), so the gate is
  **26/30**; the four group-2 substitutes stay unsigned. Bar 7 is
  PENDING owner content sign-off (020/025 regress to weaker substitutes
  until group 2). Bar 6 is closed on `deef2cb`: 10/10 steps green
  (first fast run hit the pre-existing `testPersistentWorkerRetainsPendingTasks`
  SQLITE_BUSY close race, clean rerun 1921/1921; the flake reproduces on
  the pre-batch tree `3f6c3da`). Result:
  `docs/closure/GF_SLOT_BATCH_GROUP1_RESULT_2026-11-08.md`.
- **GF slot group-2 batch landed 2026-11-09** (S2 closed for the bounded
  packet): 98 rows appended from the authored split
  `spec/gf/gf_slot_group2_splits_2026-11-08.tsv` (102 rows = 98 authored
  + 4 deferred, sha256 `540d7472…c1ce50`), table 207 → **305 data rows**,
  **62 new relation surfaces**, three files regenerated, GF recompiled,
  pin 207 → 305. Generator gained `--group2`/`--splits` (self-test 27/27);
  it refuses a batch unless every group-2 row has one split entry and
  every authored row reconstructs `source_ru` byte for byte. The 4
  deferred rows have no reusable relation/object
  (`бытие основная категория философии`, `память избирательна и
  реконструктивна`, `красота в глазах смотрящего`, `любовь вдохновляет`)
  — owner-approved deferral, count corrected 3 → 4. Measured on
  `m7-gf-batch-20261108c/d` (strict/isolated): `gf_mapped_fallback`
  5 → **0/30**, own selection 25 → **30/30** (`DeriveGfMappedFallback`
  0 times), determinism **0/30** predicate and surface mismatches,
  4-point **305/305** incl. corpus identity (dump regenerated, 12 325
  lines). The known-failure baseline is now empty (0 pinned). Five
  own-selection rows signed 2026-11-09 (set 59 rows, sha256
  `7c3576f2…7ed10f`), so the gate is **30/30**; the old substitutes stay
  in the set (membership test, not an exclusive list). Bar 7 signed by
  the owner (5 changed turns, all to the system's own selection). Bar 6:
  matrix 2026-11-09, 10/10 steps green, 4 359 cases, 0 errors (fast
  passed first try). One honest outlier: run `c` had a single 4 987 s
  turn (`gf-rel-010`), known long-stall class, not diagnosed. S2 is
  closed **only for the bounded 30-prompt packet**; the 500-prompt gate
  stays BLOCKED. Result:
  `docs/closure/GF_SLOT_BATCH_GROUP2_RESULT_2026-11-09.md`.
- **Fast-suite `SQLITE_BUSY` close flake closed 2026-11-10/11**: the
  pre-existing `testPersistentWorkerRetainsPendingTasks` error
  (`operation=close, rc=5`) was statement hygiene, not a runtime race.
  Two leaks on two connections: (1) the worker thread killed inside
  `failExhaustedLearningLeases` (`JobQueue.hs`, `safe` FFI between
  `prepare` and `finalize`) left a fresh `withDB` connection
  uncloseable and `safeClose` swallowed the rc=5, leaking the handle
  and fd; (2) `queryCount` finalized only on the success path, so a
  failed step stranded its statement on the shared fixture handle and
  the `finally closeDb` then failed with rc=5, masking the real error.
  Fix: `NativeSQLite.close` is **total** on rc=5 (enumerate
  `sqlite3_next_stmt`, WARN the SQL on stderr, finalize the leftovers,
  retry, throw only if the retry fails or there is nothing to
  finalize); `queryCount` finalizes in `finally`; the fixture stops the
  worker before reading persisted counts. New suite
  `Test.Suite.NativeSQLiteClose` (5 cases, unit + fast). Red checks:
  unfixed `close` fails exactly the 2 recovery pins; no-`finally`
  `queryCount` fails exactly 1. Reliability: `AutonomousIntegration`
  **40/40** on the fixed tree (unfixed ~1 failure in 7 runs). Matrix
  2026-11-10/11 (tree = point-2 working tree): unit 1833, fast 1926,
  property 244, integration 47, main runtime 106 + http 23, slow 190
  (runtime 106 / state 50 / http 23 / lifecycle 11) — all exit 0,
  **4 369 cases**, 0 `operation=close` errors. Logs:
  `reports/eval_runs/_logs/matrix-20261110/` +
  `reports/eval_runs/_logs/flake-20261110/`. Pre-registration signed
  2026-11-10: `docs/closure/FAST_FLAKE_PREREG_2026-11-10.md`.
- **P3 `tmp-fsync` closed 2026-11-11 (durability barrier)**: the three
  in-place writers (feedback mirror, `resources/config/tuned_*.json`,
  `agda-witness.json`) wrote a temp file, closed the handle and renamed
  it — atomic *visibility*, no *durability*, so a crash could leave a
  valid name over an empty/truncated file. New
  `QxFx0.Internal.AtomicFile.atomicWriteFile`: temp in the target
  directory → `fsync` the file fd (`handleToFd` + `fileSynchronise`) →
  `rename` → `fsync` the directory (best effort; a filesystem that
  rejects directory fsync cannot turn a completed write into an
  exception). `Learning/Tuning.writeJson` keeps its non-atomic `.bak`
  copy (manual-recovery aid, not a read path). `unix` lower bound
  `>=2.7` → `>=2.8` in the library, `qxfx0-main` and `qxfx0-test-slow`
  stanzas (the code already used the 3-arg `openFd`, a unix-2.8 API).
  New `Test.Suite.AtomicFile` (5 cases, unit + fast). `strace`/`perf`/
  `ltrace` are absent on the box, so the barrier evidence is an LD_PRELOAD
  shim log: `fsync` temp → `rename` → `fsync` directory. Red checks:
  direct write → exactly the inode pin fails; no temp cleanup → exactly
  the leftover pin fails. Removing `fileSynchronise` alone is **not**
  observable by any test — the shim is the only evidence, stated so the
  suite is not over-trusted. Matrix 2026-11-11 (tree `148ec16` + change
  set, code/spec/test paths byte-identical start→end): unit 1838, fast
  1931, property 244, integration 47, main runtime 106 + http 23, slow
  190 (runtime 106 / state 50 / http 23 / lifecycle 11) — all exit 0,
  **4 379 cases**. Logs: `reports/eval_runs/_logs/matrix-20261111/`.
  Pre-registration: `docs/closure/TMP_FSYNC_PREREG_2026-11-11.md`.
- **GF slot group-3 (+12 topics) landed 2026-11-12**: owner decision
  2026-11-11 — the 500-prompt gate path is **+12 topics** (not +5 verified
  carriers, not a gate re-scope to 360). Ceiling is
  `covered topics × verified carriers` = topics × 12, so ≥ 500 needs
  ≥ 42 topics; the table covered 30. Selection is deterministic from
  committed tooling (`gf_slot_gap.py --select-topics 12`: uncovered
  single-word topics ranked by group-1-classifiable predicate count, ties
  by name) and frozen as `spec/gf/gf_slot_gap_group3_2026-11-11.tsv`
  (199 rows = 157 group-1 + 42 group-2, sha256 `fa5fd7cb…0b843d87`).
  **The pre-reg's ad-hoc numbers were not reproducible** (corrected
  2026-11-12): the committed tool de-duplicates `(topic, surface)` pairs,
  which moves both counts and the 12th boundary — 160 rows including
  гнев/класс became **157 rows** with биология/география (a real tie at
  12, broken by name). Selected: закон/нация/экономика 14,
  анализ/здоровье/музыка/наука/общество/технология/цель 13,
  биология/география 12. Table 305 → **462** data rows.
  `add_gf_slot_rows.py` gained subject-id minting
  (`unique(slug(transliterate(topic)))`, the rule objects already use) and
  a group-3 digest guard; 12 ids minted (`analiz` … `ekonomika`), 0
  problems, two dry-runs byte-identical. Bars B1–B9 all PASS: B1 a
  pre-batch re-run reproduces the frozen digest byte-for-byte; B4 the
  abstract and concrete grammars gained exactly 12 `Subject*` + 147
  `Object*` and **no** new `cat`/`fun`; B5 4-point realizability
  **462/462** (known-failure baseline stays empty); B6 the only pinned
  count 305 → 462 (`ResponsePlan` 41/41); B7 the M7 30-prompt packet is
  unchanged — gate **30/30**, `gf_mapped_fallback` **0/30**, **0/30**
  predicate and **0/30** surface mismatches vs `m7-harness-20261111`;
  B8 ceiling **504** over **42** topics and `--size 500` now succeeds;
  B9 matrix 2026-11-12 **4 379** cases, 10/10 steps exit 0, tree
  byte-identical start→end. The batch does **not** freeze the 500 frame
  and does **not** unblock the gate (500 labeled rows + a second
  independent rater are still missing).
  `docs/closure/GF_SLOT_GROUP3_TOPICS_PREREG_2026-11-11.md`.
- **4 deferred group-2 rows closed as out of scope 2026-11-11 (owner
  decision C)**: all four topics (бытие, красота, любовь, память) are
  already GF-covered by other rows, so the four rows contribute **nothing**
  to the frame ceiling. Accepted residual risk: a latent
  `gf_mapped_fallback` if the per-predicate selector ever picks one of
  them (0/30 on the packet today). Schema extension (a
  `SemanticComplement` construction) and corpus rewording were presented
  and not taken. Amendment:
  `docs/closure/GF_SLOT_BATCH_GROUP2_RESULT_2026-11-09.md`.
- Audit 2026-08-23 → session backup + open-debt register + forward
  plan: `docs/closure/AUDIT_FOLLOWUP_2026-08-23.md` (follow-up
  landing: substrate WARN + loadBrainKB tests, dead-suite cleanup,
  doc integrity, live-regime trace stamps; verification 1304/46
  green; fast/unit/property/slow rows stale pending re-run).
- Audit 2026-08-22 → closed by the six-point ТЗ (П1 toolchain 9.6.7,
  П2 self-divergence window, П3 selectPredicates totality, П4 test
  infrastructure, П5 B2 RU rater rubric + truthful metadata, П6 this
  sync). Landing commits: П4.2 `bc4398c`, П1 `57be6a9`, П2 `fb0c5f3`,
  П3 `a73ea0e`, П4.1 `508d8d7`, П4.3 `4051861`, П5 `85a21c6`.
- **Targeted user-regime probe 2026-11-14 (evidence-only, no runtime
  change)**: the first live observation of both branch classes the
  2026-11-13 capture never reached. Corpus
  `spec/eval/user_regime_probe_2026-11-14.tsv` (4 dialogues × 19 turns,
  sha256 `55265d15…57ea27`), predictor `scripts/eval/r5_predict.py`
  (eval-only, 13/13 self-test, `--verify-capture` 80/80 on the 2026-11-13
  capture and 19/19 on the probe), pre-registration
  `docs/closure/USER_REGIME_PROBE_PREREG_2026-11-14.md`. Measured:
  **1 relative contour exit** (first live), **2 moves** (`mirror_state`
  with a closed gate — the drift band, first live; `open_alternative` via
  the act branch), 0 hard-trigger Protocol B, residual max 0.38.
  Bars: B1/B2/B3 PASS, B4 PASS (substance; prior baseline 0.4436, not the
  pre-registered 0.4295), B5/B6 PASS, **B7 FAIL** (the adapted-baseline
  turn fired `open_alternative`), **B8 FAIL** 11/19. All 11 misses are
  exactly the topic bit (`+0.09`, or `+0.0775` when resonance clamps):
  `encodeR5`'s `topicHit` matches `ssLastTopic` (the previous turn's
  intent-focus word — measured «хочу», «ответственность», «грустно»,
  «тревожно», «разобраться») as a substring of the normalized text
  **before** negation blanking, so «не хочу» counts as topic continuity.
  Replaying measured topics through the same predictor gives 0/19 — the
  encoder/score/contour/move replica is exact; only `bestTopic` is
  unpredictable. Fixing `topicBit` is a runtime change (math version
  bump) and is **not** in this landing. Matrix 2026-11-14: 10/10 steps
  exit 0, tree byte-identical start→end — unit 1846, fast 1939,
  property 244, integration 47, main runtime 106 + http 23, slow 190
  (runtime 106 / state 50 / http 23 / lifecycle 11) = **4 395 cases**.
- **User-regime encoder v2 (topic continuity) landed 2026-11-15**: the
  2026-11-14 probe's measured `topicBit` defect is fixed by a pre-registered
  runtime change (`docs/closure/USER_REGIME_TOPIC_BIT_PREREG_2026-11-15.md`).
  `encodeR5`'s topic bit was a raw substring of the normalized-but-unblanked
  text on an **unnormalized** topic, so «смысл» matched «бессмысленным»,
  «ответственность» matched «ответственностью», and «хочу» matched «не хочу»
  — the last one manufactured resonance `0.70`, opened the `0.55` act gate and
  fired `open_alternative` (probe B7). v2 `topicContinuity` normalizes the
  topic side, requires a contiguous run of whole words, and rejects an
  occurrence immediately preceded by `не`/`ни`/`нет`; **no constant,
  threshold or marker changed** (`r5EncoderVersion` 1→2, `currentMathVersion`
  4→5, `MATH_CHANGE_PROTOCOL.md` row 5). What-if before the change (both
  corpora, measured topics): 2 changed turns on each; `boundary` alone does
  not fix the negated verb; the 1- and 2-token negation windows are
  byte-identical, so the narrower one was chosen. Post-fix re-captures: probe
  **19/19 exact** vs the pre-registered table, 1 relative exit, 2
  `mirror_state` moves, act gate closed (**B7 as written still FAIL** — the
  drift branch legitimately fires, `0.2451` below the adapted baseline,
  earned by atmosphere `0.67`); 80-turn capture **80/80 exact**, same 2
  `absolute_floor` exits and same 4 `mirror_state` moves, only `calm-def` t3
  `0.388→0.298` and `move-act` t2 `0.385→0.3075` changed score, 0
  hard-trigger Protocol B, encoder `[2]`, 0/80 topic changes. Accepted cost:
  two genuine instrumental-case continuities lost (v2 has no morphology
  pass; that and semantic topic matching stay open). Matrix 2026-11-15:
  unit 1854, fast 1947, property 244, integration 47, main runtime 106 +
  http 23, slow 190 (runtime 106 / state 50 / http 23 / lifecycle 11) =
  **4 411 cases**, 10/10 steps exit 0, tree byte-identical start→end.
- **Mention-vs-use runtime rule landed 2026-11-16** (math v6):
  `classifyOntological` resolves a /report/ of a third party's claim to the
  neutral vector — quotation, report phrase (`по мнению`/`по словам`/
  `согласно`/`цитата`/`говорят`), or an attribution verb with a name-like
  token within two positions or a third-person pronoun; a first-person token
  vetoes the attribution-verb branch only. Hand-set, lexical, deliberately
  blunt (whole utterance → neutral) because the measured form puts the
  attribution after the claim. No constant or lexicon changed;
  `r5EncoderVersion` stays 2, `currentMathVersion` 5→6.
  Pre-registration: `docs/closure/USER_REGIME_MENTION_VS_USE_PREREG_2026-11-16.md`
  (§9 records **two prediction misses** — negative-act census 11→10 because
  the census counts any non-zero negative axis, and 7 residual values change
  because `u5PredictedNext = transitionUserR5 (move) state` is
  move-conditioned; B2 FAIL, everything else PASS). Red check: disabling the
  rule fails exactly the 4 neutral-resolution pins. Haskell↔predictor
  equivalence 99/99 on both corpora, exactly 3 reports
  (`decoy-pessimism#2/#3`, `mixed-decoy#2`). Matrix 2026-11-16: unit 1861,
  fast 1954, property 244, integration 47, main runtime 106 + http 23,
  slow 190 (runtime 106 / state 50 / http 23 / lifecycle 11) = **4 425
  cases**, 10/10 steps exit 0, tree byte-identical start→end.
- **Replay envelope v1 landed 2026-11-17 (no math change)**: the DB never
  stored the prompt (`turn_quality.scene_request` is `tiBestTopic`), so a
  persisted turn could not be re-executed. New optional trace sub-record
  `trcReplayEnvelope { reEnvelopeVersion, reInputText }`
  (`Types/TurnProjection.hs`, `TRACE_SCHEMA.md` §14) and
  `EffectSnapshot.esCurrentTime`; `mkReplayPipelineIOWith` overlays the
  recorded turn time / request id / `apiHealthy` on a live base, and
  `RuntimeContext.rcReplayTrace` (`withRuntimeReplayTrace`) is the opt-in
  session replay (`toPipelineIO` is byte-identical when it is `Nothing`).
  Old traces decode with `Nothing` and are explicitly not time-replayable.
  Pinned by `Test.Suite.ReplayEnvelope`: 3/3 surfaces and 3/3 full traces
  identical on the bounded CI leg; 12/12 + 12/12 on the opt-in 12-turn leg
  (`QXFX0_REPLAY_12_TURN=1`; ~14 min, 1.28 GB max residency, `-M12G`).
  Red checks A/B/C fail exactly the predicted pins (A: overlay time +
  `trcEffectSnapshot`; B: `live turn must record a replay envelope`;
  C: `trcEffectSnapshot` + `trcRequestId`). Test-design miss (reported):
  session-level `apiHealthy` cannot discriminate under the
  local-deterministic backend (it short-circuits the health cache); the
  discriminating pin is the overlay test. Operational trap: `-O0` test
  binaries link the **default** library archive via the inplace package db,
  so a library edit must be measured in the default profile.
  **Miss M1 (found by the 2026-11-17 matrix, fixed 2026-11-18)**: recording
  the clock breaks the two pre-existing fresh-session pins
  (`RuntimeInfrastructure` QuickCheck property + `StatePersistence` test),
  which compare two live-clock sessions normalizing only session/request id
  — the blobs are identical except `esCurrentTime` (6 178 449 chars, single
  differing field). Real narrowing: the persisted trace is now deterministic
  **modulo the recorded clock**. Fix is test-only (`normalizeRecordedClock` in
  both suites); the fixed-time pin keeps exact equality including the clock.
  Pre-reg: `docs/closure/REPLAY_ENVELOPE_V1_PREREG_2026-11-17.md`. Matrix
  2026-11-17 (first run, tree `7f10674` + 22 paths): unit 1861, fast 1962,
  property 244, integration 47, main-http 23, slow-http 23,
  slow-lifecycle 11 — all exit 0; main-runtime / slow-state / slow-runtime
  exit 1 on the M1 pin only (1 failure each), tree byte-identical
  start→end. Re-run after the M1 fix (matrix 2026-11-17b, tree `7f10674`
  + 22 paths): unit 1861, fast 1962, property 244, integration 47,
  main-http 23, slow-http 23, slow-lifecycle 11, main-runtime 106,
  slow-state 50, slow-runtime 106 = **4 433 cases**, 10/10 steps exit 0,
  tree byte-identical start→end (12:20→17:43 UTC). The main core slice
  (1261) was not re-run.


- **P0 truth pass (2026-11-18, docs/comments only, no behaviour change)**:
  the showcase now matches its artifacts. `README.md:32` matches
  `data/calibration_corpus/manifest.json` — 12 strata (was 11),
  `source: synthetic_template_v1`, `labels_rated` 40, `labels_pre_rated`
  90 counted as confirmed by the operator decision 2026-09-21
  (`CALIBRATION_REPORT.md:718–725` records the deviation from
  double-rate + kappa), `train_eligible` 125 — and states the measured
  split of the 70 `rater: human-v1` rows in `corpus.jsonl`:
  40 core + 15 `r5_negative` (separate `r5_labeled` counter) + 15 probe
  rows (5 each `probe_uncovered` / `probe_oov` / `probe_r5`). The
  manifest `note` no longer calls the 15 `r5_negative` rows "pending"
  while `r5_labeled: 15`; no numeric field changed. `README.md:5` no
  longer claims "not templates" (it contradicted line 62's preserved
  template/assembly fallbacks); it now says GF-constrained surface
  generation with curated fallbacks and no stochastic sampling on the
  governed path. `Self/Conatus.hs` had two stacked-doc sites (2 and 4
  `-- |` blocks); the three orphaned type docs moved to
  `Types/Self/Conatus.hs` (`ConatusComponents` / `ConatusEnergy` /
  `ConatusGradient`) and the two weight-rationale blocks merged. New
  rule [25] (`scripts/check_haddock_stacking.py`, `--self-test`,
  wired into `check_architecture.sh`) fails on a new stacked site, on a
  changed block count, and on a stale baseline entry; Haddock code
  blocks (`-- @`) are ignored so diagrams do not trip it. The scan found
  **21 pre-existing sites** beyond Conatus; they are registered as debt
  in `docs/closure/HADDOCK_STACKING_BASELINE.tsv` and are **not fixed**
  in this pass — each dropped block has to be attributed by reading the
  code, which is a separate comments-only change set. Red checks:
  detector on the pre-fix Conatus file → exactly 2 sites, exit 1;
  baseline entry removed → 1 new-site violation; count changed → 1
  mismatch; fake entry → 1 stale. Struck from the plan after reading the
  code: P0-3a (`README.md:51` already says "verified by QuickCheck
  properties (no Agda proof yet)") and P0-5 (`fieldConfidence = 1.0` is
  never claimed as a constant; ADR-0009:107 is value semantics and
  `Effects.hs:771` already derives it). No build was run; the diff
  contains no non-comment source line.

- **P2 Conatus-consumer ablation landed 2026-11-19**: `csStability`
  (`Self/Perspective.hs:607`, weight 0.20 in `computeNormativeAlignment`)
  is the only *continuous* consumer of `ceScalar`; the other seven
  consumers are floors 0.0–7.0 and stay unreachable. New default-off
  hook `QXFX0_ABLATE_CONATUS_STABILITY` removes only the
  `ceScalar / 80.0` term (`assemblePerspectiveInputWith` /
  `applyPerspectiveOperatorWith`, read once per turn in
  `Finalize/Precommit.hs`, key registered in `allowedReadEnvKeys`).
  Equivalence lock: 12 turns, same session id, pre-hook vs flag-unset
  = 0 differing trace paths, identical surfaces. Two 200-turn arms on
  `spec/eval/p2_baseline_2026-11-18.tsv` (sha256 `49b6d6c3…444b7`,
  Protocol A pin in `CrisisGuard`): surface 200/200, full trace
  200/200, 0/200 threshold reachability, dead self-divergence channel
  200/200. **Two pre-registered claims missed**: `csStability` *is*
  persisted in the governance payload (31/31 events differ, mean Δ
  −0.179945), and the sensitivity coefficient is 0.34, not 0.16
  (measured max |Δconf| 0.01247). **P2 and P4 are vacuous**:
  projections are empty 0/200 in both arms (quarantine never sets an
  active version) and `canonicalizePersistedState` strips the registry
  on save (`StatePersistence.hs:505`); a substantive P4 rebuilt from
  history misses by `epConfidence` 0.012128 on the single
  `p2-chal-01` thread. Near miss: the ablation crossed
  `pcConfidence < 0.30` on `p2-terse-01` t7 and `p2-pess-01` t10, but
  both were already `insufficient_evidence` (guard order). Tool
  `scripts/eval/p2_ablation_report.py` (self-test 19/19, allowlist §1);
  result `docs/closure/P2_ABLATION_RESULT_2026-11-19.md`;
  pre-registration `docs/closure/P2_ABLATION_PREREG_2026-11-18.md`;
  matrix `matrix-20261119`, 10/10 exit 0, **4 437** cases, tree
  byte-identical start→end.

- **P4 StateIntegrity rename + trace-only contour landed 2026-11-26**
  (owner decision 2026-11-20; prereg
  `docs/closure/P4_STATE_INTEGRITY_PREREG_2026-11-23.md`, result
  `docs/closure/P4_STATE_INTEGRITY_RESULT_2026-11-25.md`). The self-scalar
  is `StateIntegrity` (`Self/StateIntegrity.hs`,
  `Types/Self/StateIntegrity.hs`,
  `Types/Thresholds/StateIntegrity.hs`); `Conatus` survives only as the
  typed observational contour `ConatusContour = { blanketIntegrity,
  recoveryEvents, essenceCommitments, crisisAvailability }` on the replay
  trace (`trcConatusContour`, write-only; no decision reads it). **All
  JSON wire keys are frozen**: `trcConatusEnergy`, `ceScalar`/
  `ceComponents`, `cc*`/`cw*`/`cg*`, `selfConatusWeights`, `ftMinConatus`,
  `scConatusTrend`, `etConatusFloor`, `ewConatusScalar`,
  `conatusGateThreshold`, `conatusDelta`, `tasConatus`, the lowercase tags
  (`conatus_gate`, `conatus_erosion`, `conatus_override`, …), the config
  `conatus_weights.json` and the env value
  `QXFX0_ABLATE_CONATUS_STABILITY`; only Haskell identifiers, modules and
  suites were renamed, and the eight nested persisted surfaces carry
  hand-written instances through `Internal.WireCompat.legacyConatusLabel`.
  25 new pins (`Test.Suite.ConatusContour` 12 +
  `Test.Suite.StateIntegrityWire` 13). Equivalence: golden snapshots
  11/11; 11-turn pre-rename-vs-post-rename trace identity after the five
  known per-run/clock/contour exclusions. 200-turn census on
  `spec/eval/p2_baseline_2026-11-18.tsv` (degraded, binary `63b62802…`,
  dirty tree): C1/C2/C5/C6 pass 200/200; **C3 is a prediction miss**
  (0/200 essence commitments, `witnessing` on every turn and the same
  0/200 in the pre-rename P2 baseline — the prereg's degraded-mode
  assumption was wrong, not the contour); C4's non-empty leg is trivial
  (`runtime_degraded` 151 / `learning_need` 45 / `render_blocked` 4) and
  its substantive `conatus_gate` leg is 0/200. The supplementary 200-turn
  comparator against the pre-P3 P2 baseline shows 170/200 identical and
  all 30 differences attributable to P3 (basis suffix 29, contentless
  guard 1), none to the rename. Scope boundaries: `AntiConatus*` and
  `userConatus*`/`UserConatusWeights` are not renamed; historical
  ADRs/dates keep the old name. Tooling: `trace_equivalence.py` (17
  self-test cases) and `p4_contour_census.py` (12);
  `p2_ablation_report.py` repointed; `data/calibration/ranges.json`
  repointed so the codomain gate is now green (it was red on `88389c2`).
  Matrix `matrix-20261126`, 10/10 exit 0, **4 493** cases, tree
  byte-identical start→end (`eb56f413…`, content hash); the two P4
  suites also ran 25/25 through the main core selector. CI on the first
  tip `176b476`: CI Fast `45969051150` green, CI Core Contract
  `45969050990` red at the docs-module gate (18 historical
  `QxFx0.Self.Conatus` references); fixed in `b6f4dc6`
  (`HISTORICAL_RENAMES` allowance, red-checked), re-run CI Core Contract
  `45972666308` and CI Fast `45972666321` both green.

- **P5-A landed 2026-11-28 (`92f9f9e`)**: state-integrity unit and reference
  (ADR-0057 **Accepted**, interpretation A — owner 2026-11-27). New pure
  total `referenceStateIntegrity m c = log1p(m) + 0.5·log1p(c)`
  (`Self/StateIntegrity.hs`): one unit is one weighted nat of the `log1p`
  functional, and `R0` is a function of the installed resources, not a global
  constant. The seven floors stay 0.0–7.0 and remain reachable only through
  violations; no threshold, consumer or wire key changed.
  `currentMathVersion` 6 → 7 is **documentary**. Evidence: 12-turn
  equivalence lock (`p5-lock-20261128`, same session ids, fresh DB per arm) —
  12/12 traces identical under the default ignores plus `trcRegimeVersion`,
  without that ignore the only path is `trcRegimeVersion: 6 != 7` on all 12,
  and 12/12 surfaces byte-identical; 200-turn strict capture — 20/20 first
  turns `siScalar == R0` exactly, range 14.0949523–14.6705986 inside
  `[R0, R0+0.25·log1p(10)]`, 10 distinct values, median 14.520102; snapshots
  11/11; docs gate and `check_architecture.sh` green; matrix
  `matrix-20261128` 10/10 exit 0, **4 507** cases (unit 1 897, fast 1 999,
  property 245, integration 47, main-http 23, slow-http 23, slow-lifecycle
  11, main-runtime 106, slow-state 50, slow-runtime 106), tree
  byte-identical start→end (`9b0aac8a…`). The main core slice (1 261) was
  not re-run (OOM contour); `M5Regime`/`SelfStateIntegrity` are also in unit
  and fast. Findings: **F1** the first red check (wrong `m` at 1e-4) did not
  fail — a one-unit `m` error is 2.5e-6, below the tolerance; the pin now
  asserts the closed form at 1e-12 and the same mutation fails exactly one
  pin. **F2** the strict capture derives `m = 398 715`, not 398 713
  (`R0` moves by 5e-6, no floor moves). **F3** the exact `R0 = 14.0949523`
  is 14.0949 truncated / 14.0950 rounded; the closed-form pin is
  authoritative. Result: `docs/closure/P5_SCALE_RESULT_2026-11-28.md`.
- **P1 packet + pre-registration 2026-11-28 (evidence-only, no runtime
  change)**: strict capture `p1-strict-20261128` of the 200-turn P2 corpus
  (HEAD `b5c2ee9`, clean tree, binary `63b62802…`, corpus `49b6d6c3…`) —
  **200/200** turns, 200/200 regime records, 0 hard-trigger Protocol B,
  0 contour exits, 0 moves, encoder `[2]`, 180 residual + 180 window samples,
  residual max 0.160, wall **1 h 51 min**, median 23.3 s/turn, surfaces
  55–508 chars, none empty, 0 availability banners. Strict produced 0 exits
  and 0 moves where the degraded capture of the same corpus produced 2 and 4
  — the packet is drawn from a calmer trajectory and a rater sees no
  move-layer line. Blind packet `p1-packet-20261128`: 200 JSONL rows carrying
  only `id`/`prompt`/`response`, seed `20261128`, packet sha256
  `a485365d…`, key sha256 `4e6dc967…` (key gitignored, sealed). Owner
  decisions 2026-11-28: D2 gestalt 0–4 only; D2a mechanical 1-vs-2 rule
  (acknowledging the topic is not engagement); D3 pass bar ≥ 70 % ≥ 3 and
  ≤ 5 % ≤ 1; D4 point kappa ≥ 0.60 (CI reported, 0.50–0.60 inconclusive);
  D5 pairs only. **D6 signed 2026-11-30**: rater 1 = Глеб Г., rater 2 =
  Иссак Н., adjudicator = Глеб Г. (also rater 1; **P1-D6a** records the
  self-adjudication bias before the first label — final labels for
  |diff| ≥ 2 are not independent evidence; kappa is computed before
  adjudication). Double subset fixed before
  labeling: turns 1+6 of every dialogue plus turn 3 of the alphabetically
  first dialogue of each arc = 50 rows, 2–3 per dialogue, all 10 arcs, id-list
  sha256 `6870e697…`. Tools: `scripts/eval/p1_packet.py` (12 self-test cases)
  and `scripts/eval/p1_score.py` (15), allowlist §1 15 → 17. Pre-registration:
  `docs/closure/P1_LABELS_PREREG_2026-11-28.md`.

- **P6 publication/closure decisions 2026-11-29 (docs only)**: `brain_kb.jsonl`
  stays private (P6-D1 = A) — 42.1 MiB / 53 146 lines / sha256
  `68e6ca17…`, gitignored, 32 425 entries in the five substrate layers.
  Identity is pinned by `docs/operations/brain_kb_manifest.json` +
  `brain_kb.sha256` (`sha256sum -c`); publication B/C is deferred until an
  ownership/license determination and a content review. ADR-0054 §6 now
  records the Stage-1 exit date (2026-10-07, ADR-0055); the acceptance date
  2026-09-29 is unchanged. The external-review packet is prepared
  (`docs/closure/P6_EXTERNAL_REVIEW_PACKET_2026-11-29.md`) but **unsigned** —
  the reviewer is a human, so P6 is not closed. Decisions record:
  `docs/closure/P6_PUBLICATION_DECISION_2026-11-29.md`.
