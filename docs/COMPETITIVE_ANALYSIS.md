# Competitive Analysis

*Checked against official repositories and documentation on 20 December 2026. A cell says "Not verified" where this audit did not confirm a claim; it does not mean the capability is absent.*

## Summary

Existing tools already cover task execution, many metrics, tracing, datasets, experiments and CI use. Two engines verified in this audit already report uncertainty: lm-evaluation-harness computes bootstrap statistics (`bootstrap_iters`) and Inspect AI scorers report standard errors, including clustered standard errors. Eval Forge therefore cannot claim that uncertainty reporting is missing in general. Its candidate differentiation is narrower: an engine-independent manifest, paired baseline versus candidate comparison with an explicit inconclusive verdict, and trace-based failure attribution across tools. Whether that is genuinely missing is pending verification for each tool.

## Comparison Matrix

| Existing solution | Problem addressed | Supported capabilities (verified) | Technical architecture | Evaluation methodology | Known limitations | Evidence for limitations | Overlap with Eval Forge | Differentiation opportunity | Reusable components | Licensing |
|---|---|---|---|---|---|---|---|---|---|---|
| lm-evaluation-harness (EleutherAI) | Few-shot evaluation of language models on standard tasks | Many tasks; per-sample logging (`--log_samples`); configurable seeds; bootstrap statistics | Python library and command-line tool with model backends | Task-defined metrics with bootstrap standard errors | Not verified | None gathered | Execution, sample logs, uncertainty | Paired two-version verdicts and attribution (pending verification) | Task definitions; sample logs as import format | MIT |
| HELM (Stanford CRFM) | Holistic, transparent evaluation of foundation models | Standardised datasets; unified model interface; metrics beyond accuracy; web UI for prompts and responses; leaderboard | Python framework with web front end | Multi-metric evaluation across scenarios | Entered maintenance mode on 1 June 2026 | Repository README notice | Multi-metric reporting, raw output release | Application-level regression comparison | Scenario and metric definitions | Apache 2.0 |
| Ragas | Evaluation of RAG and LLM applications | RAG evaluation; agent evaluation templates; reference-free RAG metrics (per paper) | Python library | LLM-assisted metrics | Metrics depend on LLM calls | Ragas paper (method description) | RAG metrics | Statistical comparison and verdicts (pending verification) | RAG metric implementations | Apache 2.0 |
| DeepEval (Confident AI) | Unit testing of LLM applications | Pytest integration; G-Eval; DAG custom metrics; agent and RAG metrics including faithfulness; CI/CD use | Python library with optional hosted platform | Metric thresholds per test case, LLM-as-a-judge | Not verified | None gathered | Test-style gating, judge metrics | Paired intervals and inconclusive state (pending verification) | Metric implementations | Apache 2.0 |
| promptfoo | Testing prompts, agents and RAG; red teaming | Declarative configs; command line; CI/CD integration; red teaming; guardrails; assertions and metrics | Node.js command-line tool | Assertion-based tests over providers | Red team generation may use hosted services | promptfoo documentation | CI gating, guardrail tests | Statistical verdicts and attribution (pending verification) | Red team and assertion ideas; result export | MIT |
| Inspect AI (UK AI Security Institute) | Framework for LLM evaluations | Scorers including model-graded scorers; accuracy and standard error metrics; clustered standard errors; agents; tools; Docker sandboxing; log viewer | Python framework | Task, solver and scorer pipeline with metrics | Not verified | None gathered | Execution, agents, uncertainty | Cross-engine manifest and two-version comparison (pending verification) | Logs as import format; scorers | MIT |
| OpenAI Evals | Evaluating LLMs and LLM systems; benchmark registry | Registry of benchmarks; Completion Function Protocol for custom systems | Python framework and registry | Registry-defined evals | Lower recent activity (last push April 2026) | GitHub repository metadata | Benchmark registry | Statistical comparison (pending verification) | Eval definitions | MIT (licence file) |
| LangSmith (LangChain) | Observability and evaluation of LLM applications | Datasets and experiments; offline evaluation; LLM-as-a-judge online evaluators; annotation queues; tracing | Hosted platform with SDKs | Experiments over datasets with evaluators | Not verified | None gathered | Datasets, experiments, traces | Open, local, engine-independent verdicts | Trace and dataset export (pending verification) | Commercial hosted service; SDK licence not verified |
| Phoenix (Arize AI) | AI observability and evaluation | OpenTelemetry and OpenInference tracing; datasets and experiments; LLM-as-a-judge evaluators on traces and spans; code evaluator sandboxes | Self-hostable server with SDKs | Evaluators applied to traces and experiments | Not verified | None gathered | Traces, experiments, judges | Paired verdicts and attribution taxonomy (pending verification) | OpenTelemetry trace format | Elastic License 2.0 |
| MLflow evaluation | Evaluating, monitoring and improving GenAI applications | Scorers; LLM judges with guidelines; evaluation datasets; human feedback; tracing; production monitoring | Python platform with tracking server | Scorers over datasets and traces | Not verified | None gathered | Datasets, scorers, traces | Paired verdicts and diagnostic report (pending verification) | Trace and dataset formats | Apache 2.0 |

## Implications for Eval Forge

1. Do not reimplement task collections, tracing or metric libraries; import their outputs.
2. Treat lm-evaluation-harness and Inspect AI logs as the first candidate import formats, since both keep sample-level results.
3. Treat OpenTelemetry traces (Phoenix, MLflow) as a candidate trace format for agent evaluation.
4. Focus original work on the manifest, paired comparison verdicts and attribution, and verify each against the tools above before claiming it is new.

## Pending Verification

| Item | Tool |
|---|---|
| Whether paired baseline versus candidate comparison with intervals is provided | All ten tools |
| Whether statistical tests or intervals are reported | Ragas, DeepEval, promptfoo, LangSmith, Phoenix, MLflow, OpenAI Evals |
| Pairwise comparison features | LangSmith, MLflow |
| Failure classification or attribution features | All ten tools |
| Known limitations with evidence | lm-evaluation-harness, DeepEval, Inspect AI, LangSmith, Phoenix, MLflow |
| Licence terms of the SDK | LangSmith |
| Agent benchmarking frameworks | Not yet surveyed |
