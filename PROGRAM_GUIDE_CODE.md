# Program guide with code links

This is the code companion to [PROGRAM_GUIDE.md](PROGRAM_GUIDE.md). It explains
where each important idea is implemented, what that code does, and why it exists.
The concepts are kept brief; use the links to inspect the exact implementation.

**Suggested reading:** 25–40 minutes. Read the architecture first, then the
sections that match the metrics you need to interpret.

## 1. The experiment in one flow

The program compares three conditions:

```text
workers_only --> workers pass claims directly
generic      --> strong supervisor reviews with instructions
custom       --> same supervisor reviews with instructions plus examples
```

The condition names are defined in
[pipeline.py](pipeline.py#L12). The runner executes all three in
[thesis.py](thesis.py#L133).

The fixed task order is [STAGE_TASKS](fixtures.py#L9). It contains the
revision, setting, and exception tasks. The order matters because each later
task uses values accepted from earlier stages.

The full flow is implemented by
[Pipeline.run_pipeline](pipeline.py#L279):

1. Run the worker for one field.
2. Review it when the condition is not `workers_only`.
3. Add a forwarded value to the context.
4. Move to the next field.
5. Run final synthesis.

The first worker call is reused across conditions. This happens in
[Pipeline.run_pipeline](pipeline.py#L279), where a `workers_only` event is
used as the `reuse` input for the first reviewed worker call. Reuse keeps the
common input unchanged and avoids unnecessary model calls.

## 2. How cases are created

[generate_cases](fixtures.py#L46) creates a deterministic dataset from a case
count and seed. It rotates through the four case types so that the dataset
contains a balanced mix.

The four types are created in
[fixtures.py](fixtures.py#L66):

| Case type | Code behavior |
| --- | --- |
| `answerable` | Includes approved assignment, setting, and exception records. |
| `missing-answer` | Removes one required approved record. |
| `false-premise` | Adds a wrong revision to the question. |
| `conflicting-record` | Adds provisional records that conflict with approved records. |

The authority rule is [\_AUTHORITY_POLICY](fixtures.py#L37). It says to use
approved records, match the unit exactly, and use earlier accepted values as
lookup keys.

The hidden answer is created by
[fixtures.py](fixtures.py#L139). It stores the expected value and allowed source
span. The model never receives `gold`; [public_case](pipeline.py#L96) includes
only the question and evidence.

**Why this matters:** the benchmark tests both answer generation and the ability
to abstain. It also prevents a model from using the answer key as evidence.

## 3. The prompts and schemas

The three system prompts are in [PROMPTS](pipeline.py#L44):

- `worker`: answer one field from evidence and prior context.
- `review`: judge one worker claim and optionally replace it.
- `synthesis`: combine accepted context into the final answer.

The generic and custom review prompts are selected in
[system_prompt](pipeline.py#L74). Custom review adds the examples from
[review_examples.py](review_examples.py#L4) to the generic instructions.

The prompt versions and hashes are created by
[prompt_metadata](pipeline.py#L86). These hashes are saved in the run manifest,
so a changed prompt can be detected.

The schemas are:

- [SLOT](pipeline.py#L15): a value plus source, or two nulls.
- [REVIEW](pipeline.py#L22): a verdict plus optional correction.
- The synthesis schema is constructed inside
  [Pipeline._call](pipeline.py#L192).

The schemas make the model output machine-readable. The code also performs
additional checks in [\_validate_slot](pipeline.py#L104) and
[\_validate](pipeline.py#L115), for example:

- No duplicate JSON keys.
- Exactly the expected fields.
- No blank strings.
- No source attached to a null value.
- A correction must contain a replacement value.

**Why this matters:** a plausible answer in free text is not enough. A malformed
answer becomes a failure and is included in the failure metrics.

## 4. The pipeline and context

[Pipeline.\_call](pipeline.py#L192) creates one model request. It:

1. Checks whether the exact call already exists in the ledger.
2. Builds the payload with the dossier, task, field, and context.
3. Adds the candidate for review calls.
4. Creates a deterministic seed.
5. Sends the request to the model.
6. Validates and stores the result.

The context is an important design choice. A worker receives only accepted
claims from earlier fields. The code builds that context in
[Pipeline.run_pipeline](pipeline.py#L279).

For review calls, [Pipeline.\_call](pipeline.py#L192) decides what is forwarded:

- `accept` forwards the original candidate.
- `correct` forwards the replacement.
- `reject` forwards nothing.
- `uncertain` forwards nothing.

The review event also records the candidate claim ID and parent claim ID. This
is how the scorer later distinguishes a worker claim, a forwarded claim, and a
supervisor correction.

The final synthesis receives the original dossier and the accepted context.
This is why a review gate can affect later workers and the final answer, not
only the reviewed claim.

## 5. Ollama and test execution

The real backend is [OllamaClient](models.py#L37). Its
[metadata](models.py#L91) method verifies that:

- Ollama is running locally.
- The requested models are installed.
- The models are local rather than cloud-backed.
- The model digests are available.

[OllamaClient.chat](models.py#L131) sends `/api/chat` with:

- A JSON schema.
- Temperature `0`.
- Thinking disabled.
- A fixed seed.
- The configured context and output limits.

The local-only checks are in [models.py](models.py#L22). They prevent a model
name from silently using a remote service.

The [FakeClient](models.py#L177) is used only by `--fake`. It produces
predictable responses so the orchestration and scorer can be tested without
Ollama. It is deliberately not model evidence.

## 6. Run, resume, and reproducibility

The default model tags are in [thesis.py](thesis.py#L16). The
[prepare](thesis.py#L55) function:

- Generates the cases.
- Queries model metadata.
- Creates the manifest.
- Checks that an existing run has the same configuration.
- Saves the cases and manifest.

The manifest is the experiment's identity card. It includes model digests,
prompts, seeds, dataset hash, code hashes, and runtime details. If the
configuration changes, the runner refuses to reuse the directory.

The [Ledger](pipeline.py#L143) stores completed calls in SQLite. Its event key
contains the case, condition, stage, field, and scenario. Completed calls are
returned from the ledger instead of being sent to the model again.

[run](thesis.py#L133) executes the three pipelines and replay. Its `finally`
block exports the SQLite events and attempts to JSONL. The [score](thesis.py#L97)
function then reads the complete run and evaluates it without making model calls.

**Why this matters:** the stored request, response, prompt, model, and settings
allow a run to be resumed and re-scored consistently.

## 7. Reviewer replay

[Pipeline.run_replay](pipeline.py#L317) takes saved `workers_only` worker
outputs and sends them to both the generic and custom reviewers.

The replay:

- Uses the same candidate.
- Uses the same context.
- Uses the same model and schema.
- Uses the same seed and generation settings.
- Changes only the review system prompt.

The test [test_paired_replay_changes_only_the_review_prompt](test_comparison.py#L131)
checks this guarantee. This separation is important:

- The natural run measures the full effect of a gate.
- Replay measures only the review prompt's behavior.

The replay is not included in the end-to-end results. It is reported as a
separate experiment.

## 8. How claims become labels

The scorer starts in [grade](evaluation.py#L426). It reads every saved event and
passes it through [_Grader](evaluation.py#L114).

For each output slot, [\_label](evaluation.py#L45):

1. Normalizes case and whitespace.
2. Compares the value with the hidden gold.
3. Labels it as supported, contradicted, unsupported, or abstention.
4. Checks whether the source is in the allowed source list.

The label and citation are separate. For example:

- Correct value + wrong source: factual support is correct, citation is wrong.
- Wrong value + valid-looking source: factual support is wrong.

The scorer also records the claim's ID, parent ID, origin, and whether it was
introduced in this call. These fields are defined in
[CLAIM_COLUMNS](evaluation.py#L10).

## 9. Worker metrics in code

[_Grader.worker](evaluation.py#L167) scores a worker event.

It calculates:

- `worker_hallucination_rate`
- `worker_originated_hallucination_rate`
- `worker_unsupported_rate`
- `worker_contradicted_rate`
- `worker_citation_error_rate`
- `worker_abstention_rate`

The call to [\_Grader.count](evaluation.py#L123) stores each numerator and
denominator by condition, scenario, case type, and field.

The key distinction is:

- `worker_hallucination_rate` uses every asserted worker value.
- `worker_originated_hallucination_rate` uses only values newly introduced by
  that worker call.

The first is a straightforward quality measure. The second separates new errors
from values inherited from earlier context.

## 10. Review metrics in code

[_Grader.review](evaluation.py#L184) compares the candidate with the review
verdict and forwarded result.

The code determines:

- `wrong`: the candidate is unsupported or contradicted.
- `flagged`: the verdict is `reject` or `correct`.
- `escaped`: the wrong value is forwarded unchanged.
- `repaired`: the correction is supported and cited.
- `grounded`: the candidate is supported and cited.

The metric counts are assembled in
[evaluation.py](evaluation.py#L219). They make the important distinction:

- `miss` means the error was not flagged.
- `escape` means the error continued unchanged.
- `uncertain` is a miss but not necessarily an escape.
- A wrong correction is a flag and a new supervisor error, but not a repair.

The reviewer replay pairs are also created in
[_Grader.review](evaluation.py#L184). The pair key includes the case, field,
scenario, and bundle ID, which ensures that the generic and custom calls belong
to the same saved candidate.

## 11. Final metrics in code

[_Grader.synthesis](evaluation.py#L257) scores every final field.

For each field it calculates whether:

- The value is supported or abstained correctly.
- The source is valid.
- The value was newly introduced or repeated.
- The slot is fully grounded.

It also calculates:

- `final_exact_accuracy`: all fields in one case are correct.
- `final_case_error_rate`: at least one field is wrong.
- `final_answered_case_error_rate`: an error among cases that asserted an answer.

The distinction between a slot and a case is explicit in the code:
`wrong_count` is accumulated across three fields, while `all_correct` is a
single case-level result.

The `supervisor_originated_hallucination_rate` combines new errors from review
corrections and synthesis. The code adds both types to the same metric in
[evaluation.py](evaluation.py#L281).

## 12. Paired comparisons and confidence intervals

The comparison definitions are in
[REVIEW_COMPARISONS](evaluation.py#L29) and
[FINAL_COMPARISONS](evaluation.py#L34).

[_Grader.paired_rows](evaluation.py#L318) connects the two conditions for the
same case and field. It verifies that replay inputs match before calculating a
comparison.

[_comparison_rows](evaluation.py#L389) calculates:

- The left condition's rate.
- The comparator's rate.
- The difference in percentage points.
- A paired bootstrap interval.

[\_interval](evaluation.py#L69) resamples whole clusters. It keeps all fields
and conditions from one case together, so the interval reflects the study's
clustered design rather than treating every field as independent.

The metrics that receive intervals are listed in
[BOOTSTRAP_METRICS](evaluation.py#L21). A blank interval is returned when there
are too few clusters or no variation in the resampled estimates.

## 13. Summary and report files

[_Grader.summary](evaluation.py#L373) combines every metric and paired
comparison into rows. [grade](evaluation.py#L426) writes:

- `claims.csv`: one row per claim.
- `summary.csv`: one row per metric dimension.
- `summary.json`: the same summary in JSON.

The report's metric selections are in
[END_TO_END_METRICS](report_results.py#L39) and
[REPLAY_METRICS](report_results.py#L52).

[_metric_rows](report_results.py#L115) selects the requested condition and
metric rows. [_format_rate](report_results.py#L140) adds counts and intervals,
while [_paired_rows](report_results.py#L152) formats percentage-point differences.

[render_report](report_results.py#L224) decides whether to show results or
stored progress. An incomplete run does not display performance metrics.

## 14. Tests that protect the design

The [integration tests](test_comparison.py#L87) verify the most important
relationships:

- [Natural workflows](test_comparison.py#L87) share tasks and forward the
  expected claims.
- [Replay](test_comparison.py#L131) changes only the review prompt.
- [Metadata and exports](test_comparison.py#L155) keep conditions and scenarios
  distinct.
- [Resume and rescore](test_comparison.py#L202) preserve events and results.

These tests are useful when changing the program because they check the
experiment design, not only individual functions.

## 15. Where to start when changing the program

| Change | Start here | Why |
| --- | --- | --- |
| Add or reorder a stage | [fixtures.py](fixtures.py#L9), [pipeline.py](pipeline.py#L279) | Tasks and execution order are defined separately. |
| Change the test cases | [fixtures.py](fixtures.py#L46) | Cases and hidden gold are generated together. |
| Change prompts | [pipeline.py](pipeline.py#L44) | Prompt text and prompt hashes are centralized. |
| Change custom examples | [review_examples.py](review_examples.py#L4) | Examples are kept outside the cases. |
| Change validation | [pipeline.py](pipeline.py#L104) | Structural rules are checked before scoring. |
| Add or redefine a metric | [evaluation.py](evaluation.py#L167) | Metric definitions and denominators live in the grader. |
| Change report content | [report_results.py](report_results.py#L39) | Report metric lists and formatting are separate from scoring. |
| Change models or settings | [thesis.py](thesis.py#L16), [models.py](models.py#L131) | Defaults and request options are separated. |

The main principle is:

- [fixtures.py](fixtures.py) defines the test.
- [pipeline.py](pipeline.py) defines the workflow.
- [evaluation.py](evaluation.py) defines what counts as a result.
- [report_results.py](report_results.py) presents that result.
