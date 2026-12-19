# Agent Instructions for Eval Forge

Read this file and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) before starting any work. Do not redesign the project from scratch; extend the recorded design and record any change of direction as a decision record.

## Project Identity

Eval Forge is a statistically credible evaluation and regression-diagnosis framework for language models, RAG systems, AI agents and multi-stage AI workflows. It is an independent repository: it may interoperate with other projects but must run on its own.

## Core Technical Problem

Evaluation scores of probabilistic AI systems move with prompts, model revisions, sampling settings, dataset revisions, tools, evaluators and randomness. Aggregate scores rarely say whether a change is statistically meaningful, which slice caused it or which component failed. Eval Forge exists to make that judgement reproducible and honest.

## Research Objectives

| ID | Hypothesis (not a finding) |
|---|---|
| H1 | Aggregate evaluation scores conceal important failure patterns. |
| H2 | Versioned evaluation manifests improve reproducibility and regression analysis. |
| H3 | Repeated and paired evaluation can distinguish some meaningful regressions from random output variation. |
| H4 | Component-level evaluation can improve failure localisation in multi-stage workflows. |
| H5 | LLM judges require calibration and reliability testing before their scores are dependable evidence. |

## Architecture

Pipeline: evaluation manifest, schema and provenance validation, engine and system adapters, system execution, output and trace capture, sample-level result store, metric evaluation, failure classification, paired statistical comparison, regression diagnosis, report and CI status. Module list, manifest fields and result record: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

Core already designed: versioned manifests, paired sample-level comparison, bootstrap intervals and effect sizes, slice analysis, and pass, fail or inconclusive regression verdicts. Extended scope (RAG, agent, guardrail and operational evaluation, judge calibration, failure attribution) is sequenced by phase; see [docs/decisions/0001-scope-reconciliation.md](docs/decisions/0001-scope-reconciliation.md).

## Non-Goals

- A universal intelligence score or opaque composite metric.
- A replacement for lm-evaluation-harness, Inspect AI, HELM or other engines; reuse their task definitions through adapters.
- A hosted dashboard or observability platform.
- RAG-specific internals (owned by RagFabric) or speech diagnostics (owned by Indic Voice Bench).
- Causal root-cause claims from correlation alone.
- Leaderboards or third-party scores that this project did not reproduce.

## Existing Implementation Status

No source code, tests, packages or experiments exist. The repository contains documentation only. Every capability is `Designed` or `Proposed`. Never describe a designed capability as implemented.

## Current Development Phase

Phase 0 (Milestone 0): research, existing-tool comparison and evaluation schema. Next engineering task: see [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).

## Coding Conventions

- Python as the initial language; introduce another language only for a measured need.
- Layout when code starts: `src/eval_forge/`, `tests/`, `configs/`, `examples/`, `scripts/`, `docs/`, `experiments/`, `results/` (results kept out of Git unless small).
- Typed interfaces, versioned schemas (JSON Schema or typed models), modular adapters, configuration-driven runs, structured logging, explicit errors.
- Reproducible dependency management with a lock file.
- Public interfaces documented with docstrings and in `docs/`.
- No microservices or distributed infrastructure during research phases.

## Testing Requirements

- Unit tests for every metric and statistical function, with hand-computed expected values.
- Synthetic tests for statistical behaviour: known null (no difference) and known injected effects, checking false-positive rate and interval coverage.
- Edge cases: empty slices, single sample, all ties, missing baseline, partial runs, evaluator errors.
- Input validation tests for every schema, including malformed fixtures.
- Reproducibility check: rescoring stored outputs must reproduce stored metric values exactly.

## Research Integrity Requirements

- Never fabricate citations, capabilities of other tools, benchmark scores or experimental results.
- Distinguish established research, existing implementation, our hypothesis, our findings and unverified assumptions.
- Verify an existing tool's capability from its documentation or code before claiming it is missing.
- Record failed and inconclusive experiments; do not cherry-pick.
- Treat LLM judge scores as measurements with error.

## Benchmark Methodology

Follow [docs/EXPERIMENTAL_PROTOCOL.md](docs/EXPERIMENTAL_PROTOCOL.md): pre-register primary metrics, slices and thresholds; pin all versions; run paired samples; repeat runs on non-deterministic systems; report intervals, effect sizes and sample counts; never let an inconclusive verdict become pass.

## Compute Constraints

- Every early phase must run on a CPU-only laptop with no paid services.
- Development and tests use stored outputs, synthetic data and small local models.
- Never start paid API workloads or cloud resources without explicit owner approval and a recorded cost estimate.
- Secrets only through environment variables; never commit credentials.

## Documentation Requirements

- Keep [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) as the single source of truth for status.
- Record architectural decisions in `docs/decisions/` as numbered records.
- Record experiments in `docs/experiments/` using the template.
- UK English, no contractions, no em or en dashes, dates written as 20 December 2026.
- Do not name the owning organisation or individuals in repository files.

## Rules for Future Implementation

1. Do not skip the baseline and reproducible benchmark milestones to build advanced features.
2. A small validated implementation is preferable to a large unvalidated system.
3. Prefer interoperability with existing evaluation formats over duplication.
4. Do not execute untrusted model, dataset or repository code automatically.
5. Keep documentation and metadata changes separate from feature commits.

After every meaningful task:

- update project status;
- record architectural decisions;
- record completed experiments;
- update pending work and blockers;
- explain the validation performed;
- state the next logical engineering task.
