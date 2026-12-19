# Related Work

All entries below were checked against the primary source on 20 December 2026. Findings are limited to what the source states. Tool capabilities are compared in [COMPETITIVE_ANALYSIS.md](COMPETITIVE_ANALYSIS.md).

## Research Papers

### Holistic Evaluation of Language Models

| Field | Value |
|---|---|
| Authors | Percy Liang and 49 co-authors (Stanford Center for Research on Foundation Models) |
| Date | 16 November 2022 (arXiv first version) |
| URL | https://arxiv.org/abs/2211.09110 |
| Relevant findings | Taxonomy of scenarios and metrics; seven metrics (accuracy, calibration, robustness, fairness, bias, toxicity, efficiency) measured on 16 core scenarios; 30 models evaluated under standardised conditions; raw prompts and completions released. |
| Limitations | Focus on model-level benchmarking rather than comparing two versions of one application system. |
| Relationship | Precedent for multi-metric reporting and releasing raw outputs; Eval Forge reuses the principle of not collapsing metrics into one number. |
| Accessed | 20 December 2026 |

### Judging LLM-as-a-Judge with MT-Bench and Chatbot Arena

| Field | Value |
|---|---|
| Authors | Lianmin Zheng and 12 co-authors |
| Date | 9 June 2023 (arXiv first version) |
| URL | https://arxiv.org/abs/2306.05685 |
| Relevant findings | Documents position, verbosity and self-enhancement biases and limited reasoning ability of LLM judges; reports over 80% agreement between a strong judge and human preferences on its benchmarks. |
| Limitations | Agreement is measured on its own benchmarks; transfer to other domains is not established. |
| Relationship | Basis for the judge bias tests in Milestone 4 and for hypothesis H5. |
| Accessed | 20 December 2026 |

### Adding Error Bars to Evals: A Statistical Approach to Language Model Evaluations

| Field | Value |
|---|---|
| Authors | Evan Miller |
| Date | 1 November 2024 (arXiv) |
| URL | https://arxiv.org/abs/2411.00640 |
| Relevant findings | Frames evaluation questions as drawn from an unseen super-population; gives formulas for analysing evaluation data, measuring differences between two models and planning evaluation experiments; recommends reporting practices that reduce statistical noise. |
| Limitations | Statistical guidance rather than a tool; does not address trace-level attribution. |
| Relationship | Statistical grounding for paired comparison, power planning and reporting in Milestone 3. |
| Accessed | 20 December 2026 |

### Ragas: Automated Evaluation of Retrieval Augmented Generation

| Field | Value |
|---|---|
| Authors | Shahul Es and 3 co-authors |
| Date | 26 September 2023 (arXiv first version) |
| URL | https://arxiv.org/abs/2309.15217 |
| Relevant findings | Reference-free metric suite for RAG covering retrieval relevance, faithfulness of generation to context and generation quality. |
| Limitations | Metrics rely on LLM calls, so they inherit judge reliability questions. |
| Relationship | Candidate source of RAG metrics through interoperability rather than reimplementation. |
| Accessed | 20 December 2026 |

### Statistical Significance Tests for Machine Translation Evaluation

| Field | Value |
|---|---|
| Authors | Philipp Koehn |
| Date | 2004, Proceedings of the 2004 Conference on Empirical Methods in Natural Language Processing |
| URL | https://aclanthology.org/W04-3250/ |
| Relevant findings | Bootstrap resampling methods for estimating the significance of differences between systems evaluated on the same test set. |
| Limitations | Developed for corpus-level machine translation metrics. |
| Relationship | Established precedent for paired bootstrap comparison. |
| Accessed | 20 December 2026 (title, author and venue confirmed) |

## Existing Implementations

| Tool | Organisation | URL | Accessed |
|---|---|---|---|
| lm-evaluation-harness | EleutherAI | https://github.com/EleutherAI/lm-evaluation-harness | 20 December 2026 |
| HELM | Stanford CRFM | https://github.com/stanford-crfm/helm | 20 December 2026 |
| Ragas | Repository now at vibrantlabsai | https://github.com/vibrantlabsai/ragas | 20 December 2026 |
| DeepEval | Confident AI | https://github.com/confident-ai/deepeval | 20 December 2026 |
| promptfoo | promptfoo | https://github.com/promptfoo/promptfoo | 20 December 2026 |
| Inspect AI | UK AI Security Institute | https://github.com/UKGovernmentBEIS/inspect_ai | 20 December 2026 |
| OpenAI Evals | OpenAI | https://github.com/openai/evals | 20 December 2026 |
| LangSmith | LangChain | https://docs.langchain.com/langsmith/evaluation | 20 December 2026 |
| Phoenix | Arize AI | https://github.com/Arize-ai/phoenix | 20 December 2026 |
| MLflow evaluation | MLflow project | https://mlflow.org/docs/latest/genai/eval-monitor/ | 20 December 2026 |
| SciPy statistics | SciPy project | https://docs.scipy.org/doc/scipy/reference/stats.html | Not rechecked |
| Hugging Face Evaluate | Hugging Face | https://github.com/huggingface/evaluate | Not rechecked |

## Pending Verification

- Full author list and exact publication date of Koehn (2004) beyond the ACL Anthology landing page.
- Whether Hugging Face Evaluate is still maintained.
- Agent benchmarking frameworks (not yet surveyed).
- The organisation currently maintaining Ragas after the repository move.
