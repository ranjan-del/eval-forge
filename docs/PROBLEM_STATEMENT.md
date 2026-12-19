# Problem Statement

## The Problem

AI systems are probabilistic: equivalent inputs can produce different outputs, and hosted providers do not guarantee deterministic execution. Evaluation scores therefore move with prompts, model revisions, sampling settings, dataset revisions, tool configurations, scoring code and randomness.

Conventional software testing does not fully capture:

- semantic correctness and hallucination;
- retrieval quality and answer faithfulness;
- reasoning failures;
- agent task completion, tool misuse and recovery;
- workflow reliability across stages;
- safety and guardrail failures;
- quality, latency and cost trade-offs.

Most evaluations report aggregate scores. They rarely state whether an observed difference is statistically meaningful, which slice of the data drove it, which component of a multi-stage system failed, or whether the evaluator itself (for example an LLM judge) is reliable.

## Who Experiences It

| Who | How it hurts |
|---|---|
| Application engineers | A prompt or model change ships because the mean improved, while a critical slice regressed. |
| Research engineers | Model comparisons are reported without intervals, so noise is reported as progress. |
| RAG and agent builders | A failing end-to-end score gives no hint whether retrieval, generation or a tool call broke. |
| Release owners | CI gates on a fixed threshold pass silently when the test set is too small to detect a regression. |
| Evaluation teams | LLM judge scores are used as ground truth without measured agreement or bias. |

## How Existing Solutions Address It

Existing tools cover much of the execution side. lm-evaluation-harness, HELM and Inspect AI run standardised tasks across models; lm-evaluation-harness and Inspect AI report standard errors; Ragas and DeepEval provide RAG and LLM metrics; promptfoo provides declarative tests and CI integration; Phoenix, LangSmith and MLflow provide tracing, datasets and experiments. See [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md).

## What Remains Unclear

This audit has not established that any gap is universal. The open questions Eval Forge investigates are:

1. Whether a portable, engine-independent manifest plus sample-level record can make runs from different engines comparable and reproducible.
2. Whether paired comparison with explicit pass, fail and inconclusive verdicts reduces false regression and false improvement claims compared with threshold gates on means.
3. Whether component-level evaluation of traces localises failures better than end-to-end scores.
4. Whether judge calibration and bias tests change which judge-based conclusions survive.

## What Eval Forge Proposes

An evaluation layer that records every run in a versioned manifest, stores per-sample outputs and traces, compares baseline and candidate on matched samples with intervals and effect sizes, classifies failures with a structured taxonomy, and returns a diagnostic verdict. Each part is a hypothesis with measurable acceptance criteria in [ROADMAP.md](ROADMAP.md).

## When It Would Fail

- When the evaluation set is too small for any statistical method to separate signal from noise; the honest result is inconclusive.
- When a provider changes a model silently behind the same identifier; provenance records the identifier but cannot detect the change.
- When failures have no observable trace; attribution then reduces to correlation.
- When judges are miscalibrated for the target domain and no human labels exist to detect it.
