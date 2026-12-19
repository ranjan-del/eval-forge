# Research Plan

## Research Problem

Evaluation outcomes depend on task definitions, dataset versions, prompts, model revisions, tools, scoring code and randomness. Without provenance and statistical analysis, teams can mistake noise for progress or miss regressions hidden in slices. In multi-stage systems, an end-to-end score does not show which component failed.

## Hypotheses

These are hypotheses to be tested, not findings.

| ID | Hypothesis | Test (see [ROADMAP.md](ROADMAP.md)) |
|---|---|---|
| H1 | Aggregate evaluation scores conceal important failure patterns. | Count comparisons where the aggregate improves while at least one pre-declared slice regresses with a supported interval. |
| H2 | Versioned evaluation manifests improve reproducibility and regression analysis. | Reproduce runs from manifests alone; measure the share of metric differences explained by recorded field changes. |
| H3 | Repeated and paired evaluation can distinguish some meaningful regressions from random output variation. | Simulated null and injected-effect studies; false regression and missed regression rates against a mean-threshold gate. |
| H4 | Component-level evaluation can improve failure localisation in multi-stage workflows. | Injected-fault workflows; attribution accuracy with traces against end-to-end scoring alone. |
| H5 | LLM judges require calibration and reliability testing before their scores are dependable evidence. | Judge-human agreement, position and verbosity bias on labelled sets; share of conclusions that change after calibration. |

## Research Questions

1. Are apparent score changes robust under paired comparison on identical samples?
2. Which slices regress while aggregate metrics improve?
3. How sensitive are outcomes to prompt, sampling, tool and evaluator versions?
4. What sample sizes and repetition counts are needed to detect a given effect at a given error rate?
5. How often does an LLM judge disagree with human labels, and is the disagreement biased by position or length?

## Method

Freeze task and dataset versions; record model, prompt, tool, evaluator and seed in the manifest; run baseline and candidate on matched cases; preserve per-sample outcomes; use paired bootstrap or another suitable paired test; report confidence intervals, effect sizes, sample sizes and multiple-comparison caveats; pre-declare primary metrics and thresholds. Full protocol: [EXPERIMENTAL_PROTOCOL.md](EXPERIMENTAL_PROTOCOL.md).

## LLM Judge Safeguards

- Explicit rubrics.
- Blinded and swapped ordering in pairwise comparisons.
- Calibration against human-reviewed examples.
- Agreement and disagreement analysis, including inter-rater agreement among humans.
- Recorded judge prompt and judge model revision.
- Judge scores treated as measurements with error, not ground truth.

Zheng et al. (2023) documented position, verbosity and self-enhancement biases in LLM judges; Eval Forge plans to measure these per judge and domain rather than assume a published agreement rate transfers.

## Statistical Grounding

- Paired bootstrap resampling for comparing two systems on the same test set follows established practice in machine translation evaluation (Koehn, 2004).
- Miller (2024) treats evaluation questions as drawn from a super-population and gives formulas for analysing differences between two models and for planning an evaluation experiment, with reporting recommendations that reduce statistical noise.

## Research Gaps Requiring Investigation

| Gap | Why it matters |
|---|---|
| Statistical features of DeepEval, Ragas, promptfoo, Phoenix, LangSmith and MLflow evaluation | Determines whether paired intervals and verdicts are genuinely missing or already provided |
| Agent benchmarking frameworks | The directive lists them; none have been surveyed yet |
| Interchange formats of existing engines' sample logs | Determines the cost of the first import adapter |
| Practical sample sizes for typical regression suites | Determines whether most real suites will return inconclusive |
| Judge calibration methods beyond agreement rates | Needed before Milestone 4 design is fixed |

## References

See [RELATED_WORK.md](RELATED_WORK.md) for full citations and access dates.
