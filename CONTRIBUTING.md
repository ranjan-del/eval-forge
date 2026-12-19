# Contributing to Eval Forge

Eval Forge is in its research and design phase. Contributions are most useful as review of the design, verification of claims about existing tools, and, from Milestone 1, small tested modules.

## Before You Start

- Read [AGENTS.md](AGENTS.md) and [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md).
- Check the [Roadmap](docs/ROADMAP.md) for the current milestone; work outside it needs a decision record first.
- No licence has been chosen yet (see [docs/decisions/0002-licence.md](docs/decisions/0002-licence.md)). Contributions cannot be accepted under a licence until that decision is made.

## Evaluation Rules

- Keep task, dataset, scorer, prompt and model versions explicit in every manifest.
- Prefer paired comparisons on identical sample IDs and always report uncertainty and sample counts.
- Add synthetic tests for statistical behaviour: a known null case and known injected effects.
- Document judge-model limitations and human calibration for any LLM-judged metric.
- Avoid opaque composite scores; report metrics separately.
- Do not store private or licence-restricted evaluation data in public artefacts.

## Code Rules (From Milestone 1)

- Python, typed interfaces, versioned schemas, structured logging, explicit errors.
- Every metric and statistical function needs unit tests with hand-computed expected values and edge cases.
- No credentials in code or configuration; use environment variables.
- Tests must run on a CPU-only machine with no network access and no paid services.

## Research Rules

- Cite primary sources with title, authors or organisation, date, URL and access date in [docs/RELATED_WORK.md](docs/RELATED_WORK.md).
- Verify a tool's capability from its documentation or code before claiming it is missing.
- Record every experiment, including failed and inconclusive ones, using [docs/experiments/README.md](docs/experiments/README.md).

## Decisions

Significant design changes need a numbered record in [docs/decisions/](docs/decisions/README.md) with context, options, decision and consequences.

## Writing Style

UK English, no contractions, no em or en dashes, dates written as 20 December 2026, Title Case headings.

## Pull Requests

- One logical change per pull request; keep documentation changes separate from feature code.
- State the validation performed and update [docs/PROJECT_STATUS.md](docs/PROJECT_STATUS.md) and [CHANGELOG.md](CHANGELOG.md).
