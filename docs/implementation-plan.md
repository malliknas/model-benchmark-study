# Implementation plan

## Scope

Build a Python benchmark runner that executes the same tasks against multiple language models and produces reproducible, inspectable comparisons. Support local Hugging Face models and API models. This is a plan; none of the execution components below are implemented yet.

## Components

| Component | Responsibility | Acceptance check |
| --- | --- | --- |
| Configuration | Validate model entries, dataset paths, limits, repetitions, and output location | Reject invalid settings before downloading models or making requests |
| Dataset loader | Combine JSONL inputs and enforce unique IDs and valid scoring contracts | Reject duplicates across files and never include references in model inputs |
| Runner interface | Return answer, finish condition, timing, usage, and error records | Local and API adapters satisfy the same result contract |
| Local adapter | Load a pinned model with its tokenizer, apply its chat template, and generate | Disable remote repository code execution; release each model before loading the next |
| API adapter | Submit chat-completion requests with bounded timeouts and explicit retry policy | Read credentials from the environment; redact them from all saved artifacts |
| Scorers | Compute normalized exact match, finite numeric comparison, and token-set F1 | Verify edge cases and reject malformed reference data |
| Trial recorder | Save case IDs, model IDs, attempts, answers, timing, usage, and configuration | Preserve failures; refuse to overwrite an existing run |
| Aggregator | Summarize quality, categories, latency distribution, usage, and available cost | Never silently omit failed cases or replace missing costs with zero |
| Reporter | Produce JSON, CSV, HTML, and comparison charts | Escape generated text and link each summary to its underlying case records |
| CI | Exercise validation, scorers, runner contracts, and reporting offline | Use controlled adapters; do not download large models or make paid requests in routine CI |

## Proposed task format

Each JSONL row has `id`, `category`, `prompt`, `expected`, `scorer`, and `threshold`. The loader may accept optional context as a separate field, provided the same context is supplied to every compared model. References and scoring thresholds are evaluator inputs only.

Scoring rules and normalization must be documented before collecting results. A strict numerical scorer should reject prose around a number unless the task explicitly defines a different extraction rule. Lexical F1 is an overlap measure, not a semantic judge.

## Proposed run artifacts

```text
runs/<study-id>/
  manifest.json       Dataset hashes, settings, model revisions, environment
  attempts.jsonl      Every request attempt, including failures and retries
  results.jsonl       One scored record per model, case, and repetition
  summary.json        Aggregates and their denominators
  comparison.csv     Model and category summaries
  report.html        Tables, charts, and individual-case diagnostics
```

Successful latency distributions and end-to-end durations including retries should be reported separately. Local load time and warm-up time should be retained outside generation measurements. Avoid assigning a global ranking to latency measurements from different machines or different backends.

## First measured study

1. Validate the adapters with controlled test doubles and a small local model.
2. Select two small instruction models compatible with the available CPU and memory.
3. Resolve and record model revisions, tokenizer revisions, package dependencies, precision, thread count, and chat templates.
4. Use a larger, reviewed task set with category coverage. Keep the three example tasks as integration checks.
5. Run identical scheduled tasks, preserve all generated outputs, and record truncations and failures.
6. Inspect individual disagreements before interpreting aggregate scores.
7. Publish raw outputs and actual measured tables with the hardware and limitations.

The example local model IDs are candidates for this study, subject to compatibility and resource checks. No model weights have been downloaded or benchmark runs performed as part of this repository setup.

## API study

Select provider/model IDs, request limits, trial count, and a spending limit before a paid run. Keep keys outside Git and add a rate-source date for estimated costs. API models whose revisions cannot be pinned must be identified as such. Provider routing, request parameters, and measurement time belong in the run manifest.

## Decisions for the next session

- Confirm the initial local model pair and reviewed task dataset.
- Choose CPU-only support first or include CUDA in the initial implementation.
- Finalize scoring, repetition, timeout, retry, and truncation policies.
- Select API model IDs and an execution budget when preparing an API study.

The next implementation step is configuration and dataset validation, followed by the runner interface and its tests.
