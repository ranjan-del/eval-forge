# Eval Forge

**A statistically credible evaluation and regression-diagnosis framework for language models, RAG systems, AI agents and multi-stage AI workflows.**

Eval Forge is designed to tell an engineer not only whether an evaluation score changed between two system versions, but what changed, where it changed, why it may have changed and how reliable that conclusion is. It is planned as a layer that runs on top of, and interoperates with, existing evaluation engines rather than replacing them.

## Current Development Status

| Item | State |
|---|---|
| Phase | Phase 0: research, existing-tool comparison and evaluation schema |
| Milestone | Milestone 0: research and repository audit |
| Source code | None. The repository contains documentation only. |
| Installable package | None. There is nothing to install yet. |
| Experiments run | None |
| Highest capability status | `Designed` (see [Project Status](docs/PROJECT_STATUS.md)) |

No capability described below is implemented. Every capability is `Designed` or `Proposed`.

## Problem Statement

AI systems are probabilistic: equivalent inputs can produce different outputs, and scores move with prompts, model revisions, sampling settings, dataset revisions, tool configurations, evaluator changes and plain randomness. Conventional software tests do not capture semantic correctness, hallucination, retrieval quality, agent task completion, tool misuse or safety failures. Most evaluation reports give an aggregate score without saying whether a difference is statistically meaningful or which slice of the data caused it, so teams can mistake noise for progress or miss a severe regression hidden inside an improving average. Full statement: [docs/PROBLEM_STATEMENT.md](docs/PROBLEM_STATEMENT.md).

## Project Vision

A portable, version-aware evaluation record (the evaluation manifest) plus sample-level results, paired statistical comparison and structured failure attribution, so that every reported change between two system versions carries its provenance, its uncertainty and a candidate explanation. Full vision: [docs/VISION.md](docs/VISION.md).

## Intended Users

| User | Need |
|---|---|
| ML and LLM application engineers | Decide whether a prompt, model or configuration change is safe to release. |
| Research engineers | Report model comparisons with confidence intervals and effect sizes instead of bare means. |
| RAG and agent system builders | Localise a regression to retrieval, generation, tool use or state management. |
| Evaluation and safety teams | Check whether an LLM judge is reliable enough to be used as evidence. |
| CI and release owners | Gate releases on pass, fail or inconclusive verdicts rather than raw thresholds. |

## Research Questions

| ID | Question |
|---|---|
| RQ1 | Do aggregate scores conceal failure patterns that slice-level and sample-level analysis expose? |
| RQ2 | Do versioned evaluation manifests make evaluation runs reproducible and regressions traceable? |
| RQ3 | Can repeated and paired evaluation separate meaningful regressions from random output variation, and at what sample sizes? |
| RQ4 | Does component-level evaluation of multi-stage workflows improve failure localisation? |
| RQ5 | How much calibration and reliability testing does an LLM judge need before its scores count as evidence? |

These map to hypotheses H1 to H5 in [docs/RESEARCH.md](docs/RESEARCH.md). They are hypotheses, not findings.

## Technical Differentiator

Eval Forge does not aim to be another evaluation dashboard, benchmark collection or universal score. Its intended contribution is the combination of:

- an immutable, versioned evaluation manifest that pins every input to a run;
- paired, sample-level comparison of a baseline and a candidate on identical cases;
- uncertainty reporting (bootstrap confidence intervals, effect sizes, sample counts);
- explicit verdicts that distinguish a supported regression from an inconclusive difference, expected variation or an evaluator failure;
- structured failure attribution using execution traces and controlled reruns, without claiming causal root cause from correlation.

Several existing tools already provide parts of this (for example, standard errors in Inspect AI and bootstrap statistics in lm-evaluation-harness). The differentiation is a hypothesis to be tested; see [docs/COMPETITIVE_ANALYSIS.md](docs/COMPETITIVE_ANALYSIS.md).

## Capabilities

| Capability | Status | Phase |
|---|---|---|
| Versioned evaluation manifest and provenance | `Designed` | 1 |
| Deterministic evaluators (exact match, schema validity, F1) | `Proposed` | 1 |
| Sample-level result store | `Designed` | 1 |
| Adapter for one existing engine (Inspect AI or lm-evaluation-harness) | `Designed` | 2 |
| LLM evaluation categories | `Proposed` | 2 |
| RAG adapter (consumes RAG system outputs and traces) | `Proposed` | 2 |
| Paired bootstrap confidence intervals and effect sizes | `Designed` | 3 |
| Slice analysis with minimum-sample warnings | `Designed` | 3 |
| Pass, fail and inconclusive regression verdicts | `Designed` | 3 |
| Agent trace evaluation | `Proposed` | 4 |
| Guardrail evaluation | `Proposed` | 4 |
| Operational evaluation (latency, tokens, cost, errors) | `Proposed` | 1 to 3 |
| LLM judge calibration and bias tests | `Proposed` | 5 |
| Failure attribution and diagnostic reports | `Proposed` | 6 |
| CI/CD integration | `Designed` | 7 |

## Architecture

```mermaid
flowchart LR
    M[Evaluation manifest] --> V[Schema and provenance validation]
    V --> A[Engine and system adapters]
    A --> X[System execution]
    X --> C[Output and trace capture]
    C --> R[(Sample-level result store)]
    R --> E[Metric evaluation]
    E --> F[Failure classification]
    F --> S[Paired statistical comparison]
    S --> D[Regression diagnosis and verdict]
    D --> O[Report and CI status]
```

Details, module boundaries and the manifest field list: [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md).

## Installation

There is no installable code yet. No package, command-line tool or dependency set exists. Installation instructions will be added when the first module is implemented and tested.

## Usage

There are no working usage examples yet. The first usable workflow (validate a manifest, ingest sample-level results, produce a paired comparison report) is the target of Milestone 1 and Milestone 2 in the [Roadmap](docs/ROADMAP.md).

## Benchmark Methodology

Eval Forge evaluates evaluation reliability, so its own methodology is the core design. In short: freeze task, dataset and evaluator versions; pin model, prompt, tool and sampling settings; run baseline and candidate on matched sample IDs; preserve per-sample outputs; report paired differences with bootstrap confidence intervals, effect sizes and sample counts; analyse slices; and return pass, fail or inconclusive, where inconclusive never silently becomes pass. Full protocol: [docs/EXPERIMENTAL_PROTOCOL.md](docs/EXPERIMENTAL_PROTOCOL.md). Metric definitions: [docs/METRICS.md](docs/METRICS.md).

## Experimental Results

None. No experiments have been run and no benchmark scores or rankings are claimed. Experiments will be recorded in [docs/experiments/](docs/experiments/README.md), including failed and inconclusive ones.

## Roadmap

| Milestone | Phases | Goal |
|---|---|---|
| 0 | 0 | Research, tool comparison, evaluation schema |
| 1 | 1 | Deterministic evaluation and reproducible manifests |
| 2 | 2 | One engine adapter, LLM and RAG ingestion, reproducible paired report |
| 3 | 3, 4 | Statistical comparison, regression verdicts, agent trace evaluation |
| 4 | 5, 6 | Judge calibration and failure attribution |
| 5 | 3 to 6 | Controlled validation against naive baselines |
| 6 | 7 | CI/CD integration, cross-project evaluation, release |

Acceptance criteria per milestone: [docs/ROADMAP.md](docs/ROADMAP.md).

## Known Limitations

- Nothing is implemented; all capabilities are designs or proposals.
- Hosted model providers do not guarantee deterministic execution; repeated runs are required and reproducibility will be statistical, not bit-exact.
- LLM judges are measurements with error, not ground truth.
- Failure attribution can suggest likely causes; it cannot prove causation from correlation.
- The comparison with existing tools is partial; several capability claims are pending verification.

Full list: [docs/LIMITATIONS.md](docs/LIMITATIONS.md).

## Project Boundaries

- **RagFabric** (a separate project) holds RAG-specific evaluation. Eval Forge can evaluate RagFabric outputs but does not duplicate its RAG internals.
- **Indic Voice Bench** (a separate project) holds speech diagnostics. Eval Forge may consume its benchmark outputs without duplicating speech-specific analysis.

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md). Coding agents must read [AGENTS.md](AGENTS.md) and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) before starting work.

## Research References

| Reference | Source |
|---|---|
| Liang et al., Holistic Evaluation of Language Models, 2022 | https://arxiv.org/abs/2211.09110 |
| Zheng et al., Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena, 2023 | https://arxiv.org/abs/2306.05685 |
| Miller, Adding Error Bars to Evals, 2024 | https://arxiv.org/abs/2411.00640 |
| Es et al., Ragas: Automated Evaluation of Retrieval Augmented Generation, 2023 | https://arxiv.org/abs/2309.15217 |
| Koehn, Statistical Significance Tests for Machine Translation Evaluation, 2004 | https://aclanthology.org/W04-3250/ |

Full annotated list: [docs/RELATED_WORK.md](docs/RELATED_WORK.md).

## Documentation

| Document | Purpose |
|---|---|
| [Vision](docs/VISION.md) | Long-term goal and non-goals |
| [Problem Statement](docs/PROBLEM_STATEMENT.md) | The problem, who has it, current gaps |
| [Architecture](docs/ARCHITECTURE.md) | Modules, data flow, manifest and result schema |
| [Project Status](docs/PROJECT_STATUS.md) | Capability status, phase, next task, blockers |
| [Roadmap](docs/ROADMAP.md) | Milestones and acceptance criteria |
| [Research](docs/RESEARCH.md) | Hypotheses and research plan |
| [Related Work](docs/RELATED_WORK.md) | Verified references |
| [Competitive Analysis](docs/COMPETITIVE_ANALYSIS.md) | Comparison with existing tools |
| [Experimental Protocol](docs/EXPERIMENTAL_PROTOCOL.md) | How runs and comparisons are conducted |
| [Datasets](docs/DATASETS.md) | Dataset policy and candidates |
| [Metrics](docs/METRICS.md) | Metric definitions |
| [Limitations](docs/LIMITATIONS.md) | Known limitations and risks |
| [Decisions](docs/decisions/README.md) | Architecture decision records |
| [Experiments](docs/experiments/README.md) | Experiment template and register |

## Licence

No licence has been chosen yet. Until a licence file is added, no rights to use, copy or modify this work are granted beyond those allowed by law. A recommendation (Apache 2.0) is recorded as pending in [docs/decisions/0002-licence.md](docs/decisions/0002-licence.md).

## Citation

See [CITATION.cff](CITATION.cff).
