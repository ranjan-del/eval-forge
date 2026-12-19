# 0001: Scope Reconciliation

| Field | Value |
|---|---|
| Status | Accepted |
| Date | 20 December 2026 |

## Context

The first design of Eval Forge scoped a paired-evaluation and regression layer: immutable manifests, dataset and task versioning, paired sample-level comparison, bootstrap intervals and effect sizes, slice analysis, lineage and regression gates with pass, fail and inconclusive states. The project specification widens the scope to a unified evaluation and regression-diagnosis framework covering LLM, RAG, agent, guardrail and operational evaluation, plus judge calibration and failure attribution.

The two are compatible in direction but conflict in breadth and order. Building every category at once would contradict both the original design and the rule that baseline and benchmark milestones come first.

## Options Considered

| Option | Assessment |
|---|---|
| Keep the narrow paired-comparison scope | Loses component-level evaluation and attribution, which are needed for hypothesis H4 |
| Adopt the full scope and build categories in parallel | High risk of a large unvalidated system |
| Adopt the full scope, keep the paired-comparison core first, sequence the rest by phase | Preserves the existing design and its order; extends without redesign |

## Decision

Adopt the extended scope as the project's identity. Keep the already designed core (manifest, sample-level results, paired statistical comparison, slice analysis and the pass, fail and inconclusive verdict states) as the foundation. Sequence the additional categories by phase:

| Phase | Adds |
|---|---|
| 1 | Deterministic evaluators, manifests, operational measurements |
| 2 | LLM and RAG adapters (RAG through ingestion only) |
| 3 | Statistical comparison and regression detection |
| 4 | Agent trace evaluation; guardrail evaluation follows |
| 5 | Judge calibration and reliability |
| 6 | Failure attribution and diagnostic reports |
| 7 | CI/CD and cross-project evaluation |

RAG-specific internals stay in RagFabric and speech diagnostics in Indic Voice Bench; Eval Forge evaluates their outputs only.

## Consequences

- The simple paired baseline versus candidate report moves into Milestone 1, with statistical inference in Milestone 3, so the core is usable early.
- The manifest gains fields for system configuration, tool configuration, judge model, repetitions and execution traces.
- Additional categories are `Proposed` until their phase begins.

## Validation

Recorded milestone acceptance criteria in [../ROADMAP.md](../ROADMAP.md) test each addition before the next begins.
