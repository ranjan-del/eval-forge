# Architecture

*Status: `Designed`. Nothing in this document is implemented.*

## Data Flow

```text
Evaluation manifest
  -> schema and provenance validation
  -> engine and system adapters (LLM, RAG, agent, workflow, existing harnesses)
  -> system execution (with repetitions where outputs are non-deterministic)
  -> output and trace capture
  -> sample-level result store
  -> metric evaluation (deterministic, semantic, LLM judge)
  -> failure classification
  -> paired statistical comparison and slice analysis
  -> regression diagnosis and verdict
  -> report (Markdown, JSON, CSV) and CI status
```

Eval Forge can also start at the result store: results produced by another engine (for example lm-evaluation-harness sample logs or Inspect AI logs) are converted into the sample-level format and analysed without re-execution.

## Modules

| Module | Responsibility | Phase | Status |
|---|---|---|---|
| `schemas` | Versioned manifest, dataset, task, result and report schemas | 1 | `Designed` |
| `registry` | Evaluation dataset registry: version, hash, licence, slices | 1 | `Proposed` |
| `runner` | Orchestration, repetitions, retries, timeouts, seeds where supported | 1 | `Designed` |
| `results` | Per-sample outputs, traces, scores, errors, artefact references | 1 | `Designed` |
| `evaluators.deterministic` | Exact match, normalised match, F1, schema validity, retrieval metrics | 1 | `Proposed` |
| `adapters.engines` | Import from Inspect AI and lm-evaluation-harness | 2 | `Designed` |
| `adapters.models` | Model and provider calls with version pinning | 2 | `Proposed` |
| `adapters.rag` | Ingest RAG outputs and retrieval traces from external systems | 2 | `Proposed` |
| `evaluators.semantic` | Embedding and reference-based semantic metrics | 2 | `Proposed` |
| `statistics` | Paired bootstrap intervals, effect sizes, variance, multiple-comparison correction | 3 | `Designed` |
| `slices` | Stratified analysis by domain, language, difficulty and other permitted dimensions | 3 | `Designed` |
| `policies` | Thresholds, minimum sample sizes, confidence requirements, verdicts | 3 | `Designed` |
| `adapters.agents` and `traces` | Agent and workflow trace ingestion (tool calls, state, approvals) | 4 | `Proposed` |
| `evaluators.judge` | LLM judge adapters with recorded rubric, prompt and model revision | 5 | `Proposed` |
| `calibration` | Judge-human agreement, inter-rater agreement, position and verbosity bias tests | 5 | `Proposed` |
| `attribution` | Failure taxonomy, trace-based classification, controlled reruns | 6 | `Proposed` |
| `reports` | Regression diagnosis reports and CI annotations | 3, 6, 7 | `Designed` |

## Evaluation Manifest

Every evaluation run records the fields below. The manifest is immutable once a run starts; a change of any pinned field produces a new evaluation ID.

| Field | Purpose | Required |
|---|---|---|
| `evaluation_id` | Unique run identifier | Yes |
| `schema_version` | Version of the manifest schema | Yes |
| `dataset_id` and `dataset_version` | Which dataset and revision | Yes |
| `dataset_hash` | Content hash of the exact samples used | Yes |
| `task_id` and `task_version` | Task definition and revision | Yes |
| `model_identifier` | Provider and model name | Yes |
| `model_version` | Model revision or snapshot, where the provider exposes one | Where available |
| `prompt_version` | Prompt or template identifier and content hash | Yes |
| `system_configuration` | System under test settings (retriever, chunking, pipeline graph) | Yes |
| `tool_configuration` | Tools available, versions and permissions | When tools are used |
| `evaluator_version` | Scorer code version for each metric | Yes |
| `judge_model` | Judge model, revision, rubric and judge prompt hash | When a judge is used |
| `sampling_parameters` | Temperature, top-p, maximum tokens and similar | Yes |
| `random_seed` | Seed, where the system supports one | Where supported |
| `repetitions` | Number of runs per sample | Yes |
| `execution_environment` | Hardware, operating system, library versions | Yes |
| `timestamp` | Start and end time | Yes |
| `git_commit` | Commit of the evaluation code and of the system under test | Yes |
| `cost` | Recorded cost and the configured cost boundary | Yes |
| `raw_outputs_ref` | Reference to stored raw outputs | Yes |
| `execution_traces_ref` | Reference to stored traces | When traces exist |
| `metric_results_ref` | Reference to computed metric results | Yes |
| `baseline_evaluation_id` | Run this one is compared against | For comparisons |
| `slices` | Declared slice dimensions | Yes |
| `policy` | Primary metrics, thresholds, minimum samples, confidence level | For comparisons |

Hosted model providers are never assumed to be deterministic. Repetitions and the observed variance are part of the record.

## Sample Result Record

| Field | Purpose |
|---|---|
| `evaluation_id` | Link to the manifest |
| `sample_id` | Stable identifier shared across baseline and candidate |
| `repetition` | Repetition index |
| `input_hash` and `input_ref` | Input identity and location |
| `output_ref` | Raw output location |
| `trace_ref` | Execution trace location, if any |
| `scores` | Metric name, value and scorer metadata |
| `slice_labels` | Values of each declared slice dimension |
| `latency`, `tokens`, `cost` | Operational measurements |
| `status` | Completed, error, timeout or skipped |
| `error` | Structured error, if any |
| `failure_class` | Failure taxonomy label and how it was assigned |

Sensitive content is redacted or stored only in approved locations; the record holds references and hashes.

## Statistics

Comparisons are paired on identical sample IDs. Bootstrap resampling is done at the independent unit (the sample, or the cluster where samples are grouped). Reports give the interval for the difference, the effect size, sample counts and the assumptions. No significance claim is made with inadequate samples. Details: [EXPERIMENTAL_PROTOCOL.md](EXPERIMENTAL_PROTOCOL.md).

## Regression Verdicts and CI Behaviour

The policy engine supports minimum coverage, absolute and relative thresholds, confidence and effect-size conditions, and an explicit inconclusive state. Underpowered or noisy tests must not silently pass as "no regression". The three CI verdicts and the five diagnostic classes behind them are defined in [decisions/0004-regression-verdicts.md](decisions/0004-regression-verdicts.md).

## Failure Taxonomy

Proposed top-level classes: retrieval failure, context assembly failure, generation failure, reasoning failure, tool selection failure, tool argument failure, tool execution failure, permission failure, state-management failure, guardrail failure, timeout, evaluator failure and dataset ambiguity. Attribution uses traces and controlled reruns and is reported as a likely cause with its evidence, never as proven root cause.

## Boundaries

- RagFabric owns RAG-specific evaluation internals; Eval Forge consumes RAG outputs and traces through `adapters.rag`.
- Indic Voice Bench owns speech diagnostics; Eval Forge may consume its result files.
- No runtime dependency on any other project; every integration is optional.
