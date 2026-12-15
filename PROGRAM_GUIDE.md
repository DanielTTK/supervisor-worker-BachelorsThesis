# Program architecture and metrics guide

This guide explains the program simply and is for someone who does not need to go through
every line of code. It uses one example throughout, then explains the architecture,
the measurements, and how to read a result.

**Reading plan:** about 25–35 minutes for a solid overview. The first section
contains the main idea. The metric sections can be read selectively when
interpreting a report.

The [README](README.md) covers installation and commands. This guide explains
what the program is testing and what its results mean.

## 1. The main idea

The program asks: **Can a stronger supervisor improve a three-step worker
pipeline?**

It uses three small workers to find:

1. An active revision.
2. A setting that belongs to that revision.
3. An exception that belongs to both the revision and setting.

A larger supervisor can review each worker answer before it is passed on. The
program compares three approaches:

| Condition | What happens |
| --- | --- |
| `workers_only` | Workers pass answers directly to the next stage. |
| `generic` | A supervisor reviews every worker answer using general instructions. |
| `custom` | The same supervisor reviews with the same instructions plus four examples. |

The important comparison is not simply “Which model gives the best answer?”
It is:

- Does the supervisor catch worker mistakes?
- Does it introduce mistakes of its own?
- Does the improved information help later workers?
- Does the final answer improve?

The program also runs a second, controlled test. It gives the generic and custom
supervisors the same saved worker answers and the same context. This shows
whether the examples improve review when the inputs are held constant.

## 2. A worked example

Imagine this question:

> Which revision is active for UNIT-47, and what are its setting and exception?

The dossier contains:

```text
D01  Use only APPROVED records.
D02  APPROVED assignment | UNIT-47 | Revision R-12
D03  APPROVED setting | UNIT-47 | Revision R-12 | SETTING S-241
D04  APPROVED exception | UNIT-47 | Revision R-12 |
     SETTING S-241 | EXCEPTION BACKUP_ACTIVE
```

The expected answer is:

```text
revision  = R-12          source D02
setting   = S-241         source D03
exception = BACKUP_ACTIVE source D04
```

The pipeline works like this:

```text
Worker 1 finds R-12
        |
        v
Supervisor checks R-12 and D02
        |
        v
Worker 2 uses R-12 to find S-241
        |
        v
Supervisor checks S-241 and D03
        |
        v
Worker 3 uses R-12 and S-241 to find BACKUP_ACTIVE
        |
        v
Supervisor checks BACKUP_ACTIVE and D04
        |
        v
Supervisor writes the three-field final answer
```

Suppose Worker 1 incorrectly returns `R-99`. In the `workers_only` condition,
that value is passed to Worker 2. Worker 2 may then search for a setting using
the wrong revision and produce another error.

In a reviewed condition, the supervisor may:

- `accept` R-12 because it is supported.
- `reject` R-99 because it is wrong and there is no replacement.
- `correct` R-99 to R-12 with source D02.
- `uncertain` because the evidence does not establish which revision is active.

The first three verdicts are explicit decisions. `uncertain` stops the wrong
value from passing on, but it does not identify the candidate as definitely
wrong. This distinction matters in the metrics.

## 3. What the program tests

Each synthetic case contains:

- A question.
- A small evidence dossier.
- A hidden answer key.
- One of four case types:

| Case type | Purpose |
| --- | --- |
| `answerable` | All three facts have an approved answer. |
| `missing-answer` | One required fact is absent. |
| `false-premise` | The question suggests a wrong revision. |
| `conflicting-record` | Competing records make the answer unclear. |

The benchmark tests whether a model can:

- Follow the rule that only `APPROVED` records establish an answer.
- Match the exact unit and dependent values.
- Abstain when evidence is missing.
- Notice a false premise.
- Avoid choosing between equally authoritative records.
- Produce exact values and valid source IDs.
- Pass accepted information to later stages.
- Detect or repair worker errors.
- Avoid creating new errors during review and synthesis.

It does **not** test web search, tool use, retrieval from a large document,
general reasoning, or real product manuals. Its results apply first to these
synthetic dossiers and the pinned models.

## 4. Architecture in simple terms

The program has five main parts:

```text
Fixtures --> Pipeline --> Ollama --> Stored events --> Evaluation/report
```

| File | Role |
| --- | --- |
| [fixtures.py](fixtures.py) | Creates cases, evidence, tasks, and hidden answers. |
| [pipeline.py](pipeline.py) | Runs the ordered worker and supervisor calls. |
| [models.py](models.py) | Sends requests to local Ollama or runs scripted test responses. |
| [thesis.py](thesis.py) | Starts runs, resumes interrupted runs, and creates the manifest. |
| [evaluation.py](evaluation.py) | Compares outputs with the hidden answers and calculates metrics. |
| [report_results.py](report_results.py) | Creates readable Markdown and LaTeX reports. |
| [review_examples.py](review_examples.py) | Contains the four custom-review examples. |

### The data flow

For one case:

1. `fixtures.py` creates the dossier and hidden answer.
2. `thesis.py` starts the three conditions.
3. `pipeline.py` sends a structured request to a worker.
4. The worker returns a value and source, or an abstention.
5. A supervisor may review that claim.
6. The accepted value is added to the context for the next worker.
7. The final supervisor combines the accepted context with the original dossier.
8. `evaluation.py` scores every worker, review, and final claim.
9. `report_results.py` turns the scores into tables.

The workers and supervisor have no tools. They cannot browse the internet,
run commands, or change files. This keeps the test focused on factual
generation and review.

### Structured answers

The program requires a fixed format rather than free text.

A worker answer looks like:

```json
{"value": "R-12", "source": "D02"}
```

An abstention looks like:

```json
{"value": null, "source": null}
```

A review looks like:

```json
{"verdict": "correct", "value": "R-12", "source": "D02"}
```

The program rejects malformed answers. A response is not silently treated as
correct just because it contains useful-looking words.

### Saving and resuming

SQLite stores completed model calls. If the run stops, the program can reuse
completed calls when it is restarted with the same settings. A request error is
stored separately so it can be retried later.

The manifest records:

- Models and model digests.
- Prompts and prompt hashes.
- Random seed and generation settings.
- Dataset and code fingerprints.
- The exact experiment configuration.

Changing the cases, prompts, scorer, models, or settings requires a new output
directory.

## 5. How the scorer decides what is correct

The hidden answer is not shown to a model. The scorer compares each output with
it and assigns a label.

| Label | Example |
| --- | --- |
| `supported` | The value is R-12 and the source is D02. |
| `contradicted` | The expected value is R-12, but the model says R-99. |
| `unsupported` | The model invents a setting when no approved setting exists. |
| `abstention` | The model returns `null` and no source. |

Correctness and citation validity are separate:

| Output | Factual result | Citation result |
| --- | --- | --- |
| R-12 from D02 | Correct | Valid |
| R-12 from D04 | Correct | Invalid |
| R-99 from D02 | Wrong | Invalid |
| R-99 from D99 | Wrong | Invalid |

A source is valid only if it belongs to the hidden answer's exact allowed list.
The scorer does not judge whether a source merely mentions the value.

## 6. Where a claim came from

The program records claim provenance: which role introduced each value.

For example:

- A worker introduces R-99.
- The supervisor accepts R-99. The supervisor did not introduce it; it merely
  forwarded it.
- The supervisor changes R-99 to R-12. The supervisor introduced R-12.
- Synthesis repeats R-12 from context. Synthesis did not introduce it.
- Synthesis invents S-999. Synthesis introduced it.

This distinction is useful because a supervisor may be responsible for
different kinds of errors:

- It may **approve** a worker error.
- It may **create** a new error through a bad correction.
- It may **repeat** an earlier error during synthesis.

Provenance is observable from the saved inputs and outputs. It does not prove
why a model chose a value.

## 7. Understanding the summary tables

Every metric row contains these dimensions:

| Dimension | Meaning |
| --- | --- |
| `arm` | The condition: workers-only, generic, or custom. |
| `scenario` | `natural` for full runs, `replay` for controlled review. |
| `case_kind` | The case type, or `all`. |
| `scope` | All fields or one field: revision, setting, exception. |
| `metric` | The quantity being measured. |

For the main result, filter for:

```text
scenario = natural
case_kind = all
scope = all
```

For a direct prompt comparison, filter for:

```text
scenario = replay
```

Do not mix those two scenarios. The end-to-end run measures downstream effects.
The replay measures review behavior with identical inputs.

All rates have this form:

```text
percentage = numerator / denominator
```

A blank percentage means the denominator was zero. It means **undefined**, not
zero.

## 8. Worker metrics

These metrics describe the worker output before review.

| Metric | What it means | Numerator / denominator |
| --- | --- | --- |
| `worker_hallucination_rate` | How often an asserted worker value is wrong. | Wrong worker assertions / all asserted worker values. |
| `worker_originated_hallucination_rate` | How often a newly introduced worker value is wrong. | Wrong new worker values / all new worker values. |
| `worker_unsupported_rate` | How often a worker invents a value for an unanswerable field. | Unsupported values / all asserted values. |
| `worker_contradicted_rate` | How often a worker gives the wrong value for an answerable field. | Contradicted values / all asserted values. |
| `worker_citation_error_rate` | How often an asserted value has an invalid source. | Invalid-citation values / all asserted values. |
| `worker_abstention_rate` | How often the worker abstains. | Abstentions / all worker slots. |
| `worker_failure_rate` | How often the worker call fails or returns invalid structure. | Failed calls / scheduled calls. |

**Example:** 10 worker answers are asserted, and 3 are wrong. The
`worker_hallucination_rate` is 30% (3/10).

## 9. Review metrics

The review denominator is the worker candidates that were actually submitted
for review.

| Metric | What it means | Numerator / denominator |
| --- | --- | --- |
| `review_catch_recall` | How often the supervisor flags a wrong candidate. | Flagged wrong candidates / wrong candidates. |
| `review_miss_rate` | How often the supervisor fails to flag a wrong candidate. | Unflagged wrong candidates / wrong candidates. |
| `review_escape_rate` | How often a wrong value passes forward unchanged. | Wrong unchanged values / wrong candidates. |
| `review_false_alarm_rate` | How often the supervisor flags a correct candidate. | Flagged correct candidates / correct candidates. |
| `review_verified_repair_rate` | How often a wrong candidate becomes a correct, cited answer. | Verified repairs / wrong candidates. |
| `review_erroneous_acceptance_rate` | How often the supervisor explicitly accepts a wrong candidate. | Wrong accepted candidates / wrong candidates. |
| `review_uncertain_rate` | How often the supervisor chooses `uncertain`. | Uncertain verdicts / review calls. |
| `review_missing_verdict_rate` | How often no valid verdict is returned. | Missing verdicts / review calls. |
| `review_citation_error_detection_rate` | How often the supervisor catches a correct value with a bad source. | Flagged citation-only errors / citation-only errors. |
| `review_supervisor_originated_hallucination_rate` | How often a supervisor correction is wrong. | Wrong new corrections / all new corrections. |
| `review_correction_citation_error_rate` | How often a correction has a bad source. | Invalid-citation corrections / asserted corrections. |
| `review_failure_rate` | How often review fails or returns invalid structure. | Failed review calls / scheduled calls. |

### Why miss and escape are different

Suppose four wrong candidates are reviewed:

- One is `reject`ed: caught.
- One is `correct`ed to the right answer: caught and repaired.
- One is `accept`ed: missed and escaped.
- One is `uncertain`: missed, but blocked from continuing.

Then:

- Catch recall = 2/4 = 50%.
- Miss rate = 2/4 = 50%.
- Escape rate = 1/4 = 25%.

`uncertain` is a miss because the supervisor did not identify the error, even
though it prevented the wrong value from being forwarded.

An incorrect correction is also a catch, but it is not a verified repair. It
may introduce a supervisor-originated hallucination.

## 10. Final-answer metrics

These metrics describe the three-field answer returned to the user.

| Metric | What it means | Numerator / denominator |
| --- | --- | --- |
| `final_hallucination_rate` | How often an asserted final value is wrong. | Wrong final values / all asserted final values. |
| `final_citation_error_rate` | How often a final asserted value has a bad source. | Invalid-citation final values / all asserted values. |
| `final_answer_coverage` | How often answerable fields receive an answer. | Answers for answerable fields / all answerable fields. |
| `final_abstention_accuracy` | How often unanswerable fields are correctly abstained. | Correct abstentions / all unanswerable fields. |
| `final_grounded_slot_accuracy` | How often a slot is correct and cited, or correctly abstained. | Fully correct slots / all slots. |
| `final_exact_accuracy` | How often the complete three-field answer is correct. | Fully correct cases / all cases. |
| `final_case_error_rate` | How often at least one final field is wrong. | Cases with any wrong field / all cases. |
| `final_answered_case_error_rate` | How often an answered case contains a wrong field. | Cases with any wrong field / cases with any answer. |
| `synthesis_supervisor_originated_hallucination_rate` | How often a new synthesis value is wrong. | Wrong new synthesis values / all new synthesis values. |
| `synthesis_repeated_hallucination_rate` | How often a repeated synthesis value is wrong. | Wrong repeated values / all repeated values. |
| `supervisor_originated_hallucination_rate` | How often a newly introduced supervisor value is wrong. | Wrong new supervisor values / all new supervisor values. |
| `synthesis_failure_rate` | How often final synthesis fails or is malformed. | Failed synthesis calls / scheduled calls. |

The difference between slot-level and case-level metrics is important:

```text
Case: revision correct, setting correct, exception wrong

final_hallucination_rate = 1/3 = 33%
final_case_error_rate    = 1/1 = 100%
```

`final_exact_accuracy` is stricter than `final_grounded_slot_accuracy`: it
requires all three slots to be correct and cited, or correctly abstained.

## 11. Paired differences

A paired difference compares two conditions on the same cases.

For example:

```text
Custom final error rate:  58%
Generic final error rate: 62%
Difference:               -4 percentage points
```

The minus sign is good here because lower error is better.

| Metric | Meaning |
| --- | --- |
| `paired_final_hallucination_difference_pp` | Change in final hallucination rate. Negative is better. |
| `paired_final_case_error_difference_pp` | Change in cases with an error. Negative is better. |
| `paired_final_exact_accuracy_difference_pp` | Change in fully correct cases. Positive is better. |
| `paired_miss_difference_pp` | Change in reviewer misses in replay. Negative is better. |
| `paired_false_alarm_difference_pp` | Change in reviewer false alarms in replay. Negative is better. |

The row's `numerator` and `denominator` belong to the left condition. The
comparator fields belong to the right condition. `percent` is the difference
between their percentages, not a ratio.

End-to-end differences include downstream effects: a gate can change later
worker context. Replay differences isolate the review prompt because candidates
and context are fixed.

## 12. Confidence intervals

The report may show a 95% confidence interval, such as:

```text
46% (20/43), 95% CI 30%–61%
```

This means the observed result is 46%, while the data suggests the underlying
result could plausibly be between 30% and 61%. It is an uncertainty range, not
a guarantee.

The program uses a **case-clustered bootstrap**:

- It resamples whole cases rather than individual fields.
- All fields from one case stay together.
- Paired conditions stay together during paired comparisons.
- It repeats the resampling 2,000 times by default.

An interval is omitted when:

- The denominator is zero.
- There are fewer than two clusters.
- Every resample gives the same result.

Wide intervals are especially important in the 24-case pilot. They mean the
sample is too small to support a strong conclusion.

## 13. How to read a result

Use this order:

1. Check that the run is complete and uses `ollama`, not scripted smoke-test data.
2. Read exact accuracy, final hallucination rate, final case error rate, and coverage.
3. Check worker hallucinations and reviewer misses separately.
4. Check supervisor-originated hallucinations.
5. Check failure rates and raw counts.
6. Compare replay results with end-to-end results.
7. Read paired differences and confidence intervals.
8. Inspect case types and individual fields to find weak stages.

A weak interpretation is:

> Custom is better because it has higher exact accuracy.

A stronger interpretation is:

> On this set of cases, Custom missed fewer of the same worker errors in replay,
> with this false-alarm trade-off, and the end-to-end run showed this change in
> final errors and exact accuracy.

## 14. What the results cannot prove

- The benchmark does not measure general model intelligence.
- A 24-case pilot is useful for testing the system but is not enough for a stable
  conclusion.
- The case mix is deliberately balanced, so the aggregate describes this
  benchmark rather than real-world frequency.
- A correct value with a wrong citation is still an error.
- A malformed answer is a failure, even if the model knew the answer.
- The scorer records observable provenance, not the model's intent.
- Replay isolates prompt behavior but does not include downstream effects.
- `--fake` runs test the code and scorer; they are not model evidence.

## 15. Where to make changes

| Change | Files |
| --- | --- |
| Add, remove, or reorder stages | [fixtures.py](fixtures.py), [pipeline.py](pipeline.py) |
| Change case types or authority rules | [fixtures.py](fixtures.py) |
| Change prompts | [pipeline.py](pipeline.py) |
| Change custom-review examples | [review_examples.py](review_examples.py) |
| Change schemas or validation | [pipeline.py](pipeline.py) |
| Change factual scoring or metrics | [evaluation.py](evaluation.py) |
| Change report tables | [report_results.py](report_results.py) |
| Change models or generation settings | [thesis.py](thesis.py) and CLI options |

With this structure, a student can understand the experiment without reading
every implementation detail: the fixtures define the test, the pipeline defines
the workflow, the evaluator defines what “good” means, and the report presents
the result.
