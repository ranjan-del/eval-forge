# Vision

## Long-Term Goal

Every comparison between two versions of an AI system should come with three things: a complete record of what was run (provenance), an honest statement of how certain the difference is (uncertainty), and a structured account of where the difference came from (attribution). Eval Forge aims to make that the default output of an evaluation, for single models, RAG pipelines, tool-using agents and multi-stage workflows.

## What Success Looks Like

| Horizon | Outcome |
|---|---|
| Near term | A manifest and a sample-level result format that any engine's output can be converted into, plus a paired comparison report with intervals and a pass, fail or inconclusive verdict. |
| Medium term | Component-level evaluation of RAG and agent traces, with a failure taxonomy that localises regressions to retrieval, generation, tool use or state. |
| Long term | Calibrated LLM judges with measured agreement and bias, regression diagnosis reports that suggest investigation steps, and CI integration used across independent projects. |

## Principles

- **Measure before claiming.** Novelty and improvement are established by experiment, not assumed.
- **Uncertainty is part of the result.** A difference without an interval and a sample count is not reported as a finding.
- **Inconclusive is a valid answer.** Underpowered or noisy comparisons are labelled inconclusive, never pass.
- **Complement, do not replace.** Reuse established engines and task definitions through adapters.
- **Small and validated first.** A small, tested capability beats a large unvalidated one.
- **Affordable by default.** Early phases run on a CPU-only machine without paid services.

## Non-Goals

- A universal intelligence score, leaderboard or opaque composite metric.
- A hosted observability or dashboard product.
- Rebuilding benchmark task collections that existing engines already maintain.
- RAG-specific internals (RagFabric) or speech diagnostics (Indic Voice Bench).
- Causal root-cause claims from correlation alone.
