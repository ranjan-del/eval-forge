# Project Status

*Last updated: 20 December 2026.*

This file is the single source of truth for what exists. Read it before starting work and update it after every meaningful task.

## Summary

| Item | State |
|---|---|
| Current phase | Phase 0: research, existing-tool comparison and evaluation schema |
| Current milestone | Milestone 0: research and repository audit |
| Source code | None |
| Tests | None |
| Experiments run | None |
| Licence | None chosen; decision 0002 pending owner decision |
| Tags and releases | None |

## Capability Status

Status words: `Proposed`, `Researched`, `Designed`, `Implemented`, `Tested`, `Experimentally validated`, `Rejected`, `Deferred`.

| Capability | Status | Notes |
|---|---|---|
| Evaluation manifest and provenance | `Designed` | Field list in [ARCHITECTURE.md](ARCHITECTURE.md) |
| Dataset and task versioning | `Designed` | Hash and version fields defined |
| Sample-level result store | `Designed` | Record defined |
| Deterministic evaluators | `Proposed` | Milestone 1 |
| Engine adapters (Inspect AI, lm-evaluation-harness) | `Designed` | First adapter choice not yet made |
| LLM evaluation categories | `Proposed` | Milestone 2 |
| RAG evaluation adapter | `Proposed` | RAG internals stay in RagFabric |
| Paired comparison | `Designed` | Core of the existing design |
| Bootstrap intervals and effect sizes | `Designed` | Milestone 3 |
| Slice analysis | `Designed` | Milestone 3 |
| Pass, fail and inconclusive verdicts | `Designed` | Decision 0004 |
| Operational evaluation (latency, tokens, cost) | `Proposed` | Recorded per sample from Milestone 1 |
| Agent trace evaluation | `Proposed` | Milestone 3 |
| Guardrail evaluation | `Proposed` | Milestone 3 or later |
| LLM judge adapters | `Proposed` | Milestone 4 |
| Judge calibration and bias tests | `Proposed` | Safeguards listed in [RESEARCH.md](RESEARCH.md) |
| Failure attribution | `Proposed` | Milestone 4 |
| Regression diagnosis report | `Proposed` | Milestone 4 |
| CI/CD integration | `Designed` | Milestone 6 |
| Existing-tool comparison | `Researched` | Partial; see pending verification list |

## Minimum Viable Research Implementation

The smallest version that can test hypotheses H2 and H3:

1. Manifest and sample result JSON Schemas with a validator.
2. Deterministic evaluators (exact match, normalised match, token F1, JSON validity).
3. Import of sample-level results from one existing engine.
4. Paired bootstrap interval and effect size for the difference between baseline and candidate.
5. Policy with pass, fail and inconclusive verdicts and a minimum sample count.
6. Markdown and JSON report.
7. Synthetic test suite with a known null and injected effects.

It runs on stored outputs, needs no GPU, no network and no paid API.

## Next Engineering Task

Write the evaluation manifest and sample result JSON Schemas (version 0.1) covering every field in [ARCHITECTURE.md](ARCHITECTURE.md), with a Python validator and valid and malformed fixtures (Milestone 1, acceptance criterion 1).

## Blockers

| Blocker | Effect |
|---|---|
| No licence chosen | External contributions and reuse cannot be accepted; does not block internal schema work |
| Pending verification of several tool capabilities | Differentiation claims remain hypotheses |
| First engine adapter not chosen | Blocks Milestone 2, not Milestone 1 |

## Dependencies (Proposed, Not Installed)

| Dependency | Purpose | Phase |
|---|---|---|
| Python 3.11 or later | Implementation language | 1 |
| jsonschema or pydantic | Schema validation | 1 |
| NumPy and SciPy | Statistics | 1 to 3 |
| PyYAML | Manifest files | 1 |
| pytest | Tests | 1 |
| inspect-ai or lm-eval (optional) | Engine import adapters | 2 |

## Hardware Requirements

| Phase | Requirement |
|---|---|
| Milestones 0 to 1 | Any laptop; CPU only; 8 GB memory is sufficient for stored-output analysis |
| Milestone 2 | CPU only; up to 16 GB memory for a small local model |
| Milestones 3 to 5 | CPU only for statistics and synthetic studies; optional GPU or paid judge API only with an approved cost estimate |
| Milestone 6 | CI runner without GPU |

## Validation Performed

Documentation review only. Capability claims about existing tools were checked against their repositories and documentation on 20 December 2026; see [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md).
