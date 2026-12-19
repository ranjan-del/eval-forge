# Roadmap

Milestones follow the shared milestone structure (0 to 6) and map onto the eight project phases (0 to 7). A milestone is complete only when every acceptance criterion is met and recorded in [PROJECT_STATUS.md](PROJECT_STATUS.md). No milestone may be skipped.

## Phase and Milestone Map

| Milestone | Name | Project phases |
|---|---|---|
| 0 | Research and repository audit | Phase 0: research, existing-tool comparison and evaluation schema |
| 1 | Correct minimal baseline | Phase 1: deterministic evaluation and reproducible manifests |
| 2 | Reproducible benchmark | Phase 2: LLM and RAG evaluation adapters |
| 3 | Diagnostic capability | Phase 3: statistical comparison and regression detection; Phase 4: agent trace evaluation |
| 4 | Proposed differentiated feature | Phase 5: judge calibration and reliability; Phase 6: failure attribution and diagnostic reports |
| 5 | Controlled validation against baselines | Validation of Phases 3 to 6 |
| 6 | Documentation, reliability and release preparation | Phase 7: CI/CD integration and cross-project evaluation |

## Milestone 0: Research and Repository Audit

- [x] Audit repository content and history.
- [x] Reconcile existing design with the extended scope (decision 0001).
- [x] First competitive analysis of ten existing tools.
- [ ] Verify the pending capability claims in [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md).
- [ ] Draft manifest and sample result schemas as JSON Schema files.

**Acceptance criteria:**

1. Every tool in the competitive matrix has its capability cells verified against documentation or code, or explicitly marked pending.
2. Manifest schema draft covers all 25 fields listed in [ARCHITECTURE.md](ARCHITECTURE.md).
3. Licence decision 0002 is resolved by the owner.

## Milestone 1: Correct Minimal Baseline

- [ ] Manifest and result schemas with a validator.
- [ ] Deterministic evaluators: exact match, normalised match, token F1, JSON schema validity.
- [ ] Sample-level result store (JSONL on local disk).
- [ ] Simple paired baseline versus candidate report (per-sample differences, no inference yet).

**Acceptance criteria:**

1. The validator accepts 100% of at least 10 valid fixture manifests and rejects 100% of at least 20 malformed fixtures with a specific error.
2. Each deterministic evaluator matches hand-computed values on at least 30 test cases, including empty, Unicode and whitespace edge cases.
3. Rescoring stored outputs reproduces stored metric values exactly on three consecutive runs.
4. All tests run on a CPU-only machine with no network in under 2 minutes.

## Milestone 2: Reproducible Benchmark

- [ ] Import adapter for one existing engine (Inspect AI logs or lm-evaluation-harness sample logs; choice recorded as a decision).
- [ ] Model adapter for one small local model.
- [ ] RAG adapter that ingests outputs and retrieval traces in a documented format, with Recall@K, Precision@K, MRR and NDCG.
- [ ] Public synthetic and openly licensed example suite.

**Acceptance criteria:**

1. Results imported from the chosen engine for one public task reproduce that engine's reported aggregate metric to within rounding.
2. Two runs of the local model with fixed seed and greedy decoding on the example suite give identical outputs on at least 99% of samples; any difference is recorded.
3. Retrieval metrics match hand-computed values on at least 20 fixtures.
4. A full run of the example suite completes on a CPU-only machine with at most 16 GB of memory.

## Milestone 3: Diagnostic Capability

- [ ] Paired bootstrap confidence intervals, effect sizes and variance analysis.
- [ ] Slice analysis with minimum-sample warnings and multiple-comparison correction.
- [ ] Policy engine with pass, fail and inconclusive verdicts and five diagnostic classes.
- [ ] Agent and workflow trace ingestion with tool selection, argument and execution metrics.

**Acceptance criteria:**

1. On 1,000 simulated null comparisons, the fail verdict rate is at most the configured error rate plus 1 percentage point (for example at most 6% at a 5% level).
2. Nominal 95% bootstrap intervals achieve between 93% and 97% coverage on synthetic data with known effects.
3. Detection rate is reported for at least three injected effect sizes and three sample sizes.
4. Every comparison below the configured minimum sample count returns inconclusive, verified by test.
5. Agent trace metrics match hand-labelled values on at least 20 synthetic traces.

## Milestone 4: Proposed Differentiated Feature

- [ ] Judge adapter with recorded rubric, prompt and model revision.
- [ ] Judge calibration: judge-human agreement, inter-rater agreement, position and verbosity bias tests.
- [ ] Failure taxonomy and trace-based attribution with controlled reruns.
- [ ] Regression diagnosis report covering the ten items in the design.

**Acceptance criteria:**

1. Judge agreement with human labels is reported with an interval on a labelled set of at least 200 items.
2. Position bias is measured by order swapping on every pairwise item and reported as a rate with an interval.
3. On at least 50 synthetic workflows with injected faults of known class, attribution accuracy is reported per class with an interval.
4. The diagnosis report is produced for every comparison and lists individual failed examples.

## Milestone 5: Controlled Validation Against Baselines

- [ ] Compare the regression verdict against a naive mean-threshold gate.
- [ ] Compare trace-based attribution against end-to-end scoring alone.
- [ ] Compare calibrated against uncalibrated judge conclusions.

**Acceptance criteria:**

1. Each comparison is a registered experiment in [experiments/](experiments/README.md) with pre-declared success and failure criteria.
2. False regression and missed regression rates are reported for both the verdict engine and the naive gate on the same synthetic and real comparisons.
3. Results are published whether they support or refute the hypotheses.

## Milestone 6: Documentation, Reliability and Release Preparation

- [ ] CI integration (exit codes and annotations for pass, fail and inconclusive).
- [ ] Second engine adapter.
- [ ] Cross-project evaluation using result files from at least one independent project.
- [ ] Published schema, adapter guide, example suite and limitations.

**Acceptance criteria:**

1. A CI job returns distinct exit codes for the three verdicts, verified by integration tests.
2. Results from two engines are analysed through the same report without code changes.
3. A new user can reproduce the example comparison from a clean checkout following the README alone.
4. External review is requested and its findings recorded.
