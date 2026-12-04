# Model Benchmark Study

## Project status

Planning stage. This repository records the proposed benchmark design, example input formats, and implementation tasks. The model runners, scoring pipeline, reports, and tests have not been implemented. No benchmark results have been collected.

## Objective

Compare multiple language models using the same task datasets, documented generation settings, explicit scoring rules, and recorded execution conditions. Support both models executed locally through Hugging Face Transformers and models accessed through an API.

The benchmark will measure response quality and execution characteristics separately. It will retain individual responses and failures so that an aggregate score can be inspected against its underlying cases.

## Proposed workflow

```mermaid
flowchart TD
    A[Task datasets and benchmark configuration] --> B[Validate inputs and identify model revisions]
    B --> C[Construct common task messages]
    C --> D[Local Hugging Face runner]
    C --> E[API runner]
    D --> F[Record responses timing usage and errors]
    E --> F
    F --> G[Apply the same scoring rules]
    G --> H[Aggregate by model and task category]
    H --> I[Save comparison tables charts and case reports]
```

### Step-by-step procedure

```mermaid
flowchart TD
    A[1. Select the models to compare] --> B[2. Select one or more task datasets]
    B --> C[3. Set generation limits and repetition count]
    C --> D[4. Run each model on every task]
    D --> E[5. Record the complete answer and execution measurements]
    E --> F[6. Score each answer against its reference]
    F --> G[7. Keep failures and timeouts in the report]
    G --> H[8. Compare quality latency usage and available cost data]
    H --> I[9. Inspect differing answers before drawing conclusions]
```

## Planned model backends

| Backend | Intended implementation | Required inputs |
| --- | --- | --- |
| Local | Hugging Face Transformers, one model loaded at a time | Model identifier, revision, device, data type |
| API | OpenRouter chat completions as the initial adapter | Model identifier and an environment-provided API key |

Additional API providers can implement the same runner interface. API keys must not appear in configuration files, logs, or committed results. Example model identifiers in this repository are configuration examples, not tested models or published comparisons.

## Proposed measurements

| Measurement | Definition and reporting rule |
| --- | --- |
| Answer score | Exact, numerical, or token-set F1 scoring, selected per task |
| Pass rate | Cases meeting their task threshold divided by all scheduled cases; failed requests score zero |
| Category scores | Separate summaries for arithmetic, factual questions, instruction following, and supplied custom categories |
| Latency | Wall-clock duration of each generation request, excluding local model loading and separately recorded warm-up |
| Token usage | Input and output counts from the local tokenizer or API response; unavailable values remain null |
| Generation rate | Output tokens divided by generation duration, labeled by backend and tokenizer |
| Cost | Provider-reported cost when available, otherwise a labeled estimate using dated user-supplied rates; unavailable cost remains null |
| Reliability | Error, timeout, truncation, and retry counts |

Local CPU latency and remote API latency reflect different execution conditions. They must be labeled separately. Token counts depend on each model's tokenizer, so tokens per second should not be treated as a universal measure across models. Time to first token will require streaming support and is deferred.

## Experimental protocol

- Use identical task content and scoring rules for every model. Keep reference answers outside model requests.
- Record model identifiers, resolved revisions where available, provider details, dataset hashes, software dependencies, hardware, and timestamps.
- Record shared generation controls and backend-specific settings. Preserve each model's native chat template and disclose formatting differences.
- Separate loading and warm-up from measured requests. Record truncation and stop conditions.
- Repeat trials and retain each observation. Do not present deterministic decoding as a guarantee of identical API outputs.
- Use fixed seeds where supported. Record unsupported parameters instead of assuming they were applied.
- Apply declared timeout and retry limits. Retain failed attempts and distinguish request latency from latency including retries.
- Report per-category scores as well as the overall result. Preserve failures in the denominator.
- Keep smoke tests, synthetic demonstrations, and measured model comparisons clearly identified.

The first measured study is intended to compare two small local instruction models on CPU. An API comparison will require selected model IDs and credentials before execution. No paid API calls are authorized by this planning setup.

## Example inputs and planned commands

The [example configuration](configs/benchmark.example.json) and [sample tasks](data/sample-tasks.jsonl) define proposed input formats. These formats may be refined during implementation. The sample contains only three manually written tasks and is suitable for initial integration checks; it is not a representative benchmark dataset.

Proposed commands, **not yet implemented**:

```sh
python -m model_bench run --config configs/benchmark.example.json --output runs/study-01
python -m model_bench report --run runs/study-01
```

The configuration will accept multiple dataset paths and multiple model entries. The intended report includes JSON and CSV records, a self-contained HTML comparison, and charts of quality and latency. Missing measurements will remain explicit rather than being filled with invented values.

## Implementation plan

The detailed tasks and acceptance checks are recorded in [the implementation plan](docs/implementation-plan.md). Work will resume with the runner interface, strict configuration validation, and isolated local/API adapters.

| Stage | Deliverable | Status |
| --- | --- | --- |
| 1 | Project scope, protocol, example configuration, and sample tasks | Recorded |
| 2 | Dataset validation, shared runner interface, and scoring functions | Planned |
| 3 | Local model and API execution adapters | Planned |
| 4 | Trial storage, comparison tables, and report generation | Planned |
| 5 | Automated tests and CI checks | Planned |
| 6 | Measured local comparison and documented results | Planned |
| 7 | API comparison with selected models and credentials | Planned |

## Limitations

The repository currently contains design material only. Scores on small custom datasets will not establish general model superiority. Prompt formatting, model size, inference software, hardware, API routing, generation limits, and task coverage can affect conclusions. Model licensing and provider terms must be checked for the models selected for an actual run.

## License

MIT. See [LICENSE](LICENSE).
