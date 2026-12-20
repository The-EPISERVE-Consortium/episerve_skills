---
name: episerve-benchmarks
description: Use only when the request explicitly asks about EPISERVE benchmarks -- list or show benchmarks, read a leaderboard, get the run spec to run a model on a benchmark's pinned data, add a finished model run to a leaderboard, or design (create, check, finalize, copy, publish, delete, retire) a benchmark. Not triggered by default; for plain catalog queries use episerve-data-access and for starting a model run episerve-model-runs.
---

# EPISERVE benchmarks

A **benchmark** fixes one time series (a processed dataset QID, a target
column, a date column and any number of equality filters), an **input
range** (what a model may see) and a **reference range** (`test_start` ..
`test_end`, what forecasts are scored against), and pins ONE lakeFS commit of
the data once it is final. A model run made from it is an **entry**: scored
once when added, then ranked on the benchmark's **leaderboard**.

A benchmark has a QID from the moment it is created and keeps it when it is
finalized (`qid` in the JSON of `show`, `drafts`, `create`, `copy`). **A new or
copied draft is public at once**: it is listed in the catalog marked `[draft]`
and its history is permanent, also after the draft is deleted. A **private
draft** has `qid: null`. A private draft becomes public, permanently, when its
creator publishes or finalizes it (finalizing gives it a new QID); it cannot be
copied before it is published (`409`, "publish it first").

This skill uses the latest `episerve` CLI release. If `episerve benchmark -h`
fails, the installed client is outdated -- say so and ask for an update rather than working around it.
Connection variables and the daily-rotating `EPISERVE_API_KEY` are the same as
in `episerve-data-access`; read that skill for `list` and `item`, and
`episerve-model-runs` for starting a run.

Only act if the request explicitly asks. Reading is harmless; every write
below is only done when the request says so.

## Before you start

This skill needs the `episerve` CLI. Check it with `command -v episerve && episerve --cli-version` (exit 0 = up to
date, 1 = a newer release exists, 2 = check failed). If it is missing or outdated, say so and give the user the
install line from `episerve-data-access` ("Before you start"); do not install anything unless the request asks you to.
If the binary is not found and the user does not want to install it, use **`episerve-benchmarks-rest-fallback`**
(the same operations with `curl`).

## Reads (no login needed)

A benchmark is named by its QID (`Q1792274309877`) or by its number (`3`); both work in every command.
A private draft has no QID and is named by its number. `benchmark list` shows final benchmarks only;
drafts are in `benchmark drafts` (needs a token), and `show` of a draft needs a token too.

```bash
episerve benchmark list                               # final benchmarks + entry counts
episerve benchmark show 3                             # definition and state
episerve benchmark leaderboard 3                      # best entry per model, ranked
episerve benchmark leaderboard 3 --rank-by interval_score --all-runs
episerve benchmark run-spec 3                         # what a run needs (final benchmarks only)
```

`--rank-by`: `mae` (default, lower is better), `interval_score`, `rmse`
(lower is better), `coverage` (share inside the 80% interval, closest to 0.8
is best). Output is JSON on stdout; the banner goes to stderr. A leaderboard
only reads stored scores -- it makes no call to the data stores.

`run-spec` returns `benchmark_id`, `dataset_qid`, `data_commit`,
`input_data_files` (`[[generated-input-file-URI-with-?version=, file-name]]`),
`data_transformation_sql` (empty: the file is used as it is), `input_columns`, `config` (e.g. `prediction_length`,
`prediction_offset`) and the test range. It has the shape of a model-run
request but lacks the model.

## Running a model on a benchmark

1. `episerve benchmark run-spec <id> > spec.json`
2. Add `model_image` (and `model_tag`) and the model's own `config` keys to
   `spec.json`, keeping the benchmark's `input_data_files` **unchanged** -- the input file must
   be read in that version, and nothing else, or the run is refused later. A
   `data_transformation_sql` on that file is allowed (e.g. to leave out covariate
   columns: `SELECT "date", "target" FROM df`); the leaderboard then shows the
   columns the run used. `run-spec` fills only
   `prediction_length` and `prediction_offset`; the model's other required keys
   (commonly `history_length`: the number of input rows) are yours
   to add -- see "The config" in `episerve-model-runs`.
   Alternatively `episerve run write-config --from-spec spec.json --model
   <QID> --config '{...}' -o params.json` builds the request: it keeps the
   benchmark's input, SQL and `prediction_*` values, refuses a conflicting
   `--config`, checks the config against the model card and starts nothing.
3. If both client and API support it, `episerve run start spec.json --dry-run`
   (or `params.json`) checks the request and run permission without scheduling a job. It needs a
   login with the `runs` right. An unchecked model config exits non-zero; inspect
   the warnings. It does not check the input data, image or execution.
4. `episerve run start spec.json` (or `params.json`; a real cluster job -- only when the
   request asks; see `episerve-model-runs`). Wait for the run to finish
   and note its run QID.
5. `episerve benchmark add-entry <id> <run-QID>` (needs the token of an **admin**; others get `403` -- report it).

A run can be added only if it succeeded, read exactly the benchmark's generated
input file in the stored version and nothing else, and forecasts every observed
date in the reference range. Coverage and interval score need the
`<target>_q10` and `<target>_q90` columns in `predictions.tsv`.

A just-finished run appears in the catalog after about a minute:
an `add-entry` for an unknown run QID fails with 404 -- wait a minute and retry,
not in a tight loop. If the run is refused (422), the reason is printed and
nothing is stored; report it verbatim. A run that is already on the board
returns 409.

## Writes (need a token)

Writes need a personal token that expires after one day. Get it with `episerve login` (the account's email and
password, from `EPISERVE_USERNAME` / `EPISERVE_PASSWORD` or the flags `-u` / `-p`); it saves the token as
`EPISERVE_API_KEY` in `./.env`, which `episerve` reads. `episerve login status` shows when it expires. In the task
runner the token is already set. If there are no credentials, say so; do not guess them.

All need `EPISERVE_API_KEY` (or `--api-key`); `401`/`403` means missing or
expired -- report it, don't retry in a loop.

```bash
episerve benchmark drafts                              # list drafts
episerve benchmark create benchmark.json               # or an inline JSON string
episerve benchmark update 3 '{"test_end": "2026-08-31"}'   # drafts only; null clears an optional field
episerve benchmark check 3                             # read-only: problems, warnings, forecast length, generated columns
episerve benchmark finalize 3
episerve benchmark copy 3                              # new draft with the same definition
episerve benchmark publish 3                           # make a private draft public; permanent
episerve benchmark delete 3                            # remove a never-finalized draft from the catalog
episerve benchmark retire 3
episerve benchmark remove-entry 3 <entry-id>           # soft delete; add-entry again recomputes
```

`create` JSON -- required: `name`, `dataset_qid`, `target_column`,
`date_column`, `test_start`, `test_end` (dates `YYYY-MM-DD`); optional:
`description`, `filters` (a list of equality filters
`{"column": ..., "value": ...}` that together select a single series; use as many as the
series needs, e.g. region and age group; `filter_column`/`filter_value` still work for one),
`history_start`, `history_end` (empty = the last
observation before `test_start`), `input_filename` (default `input.parquet`).
`covariates` (optional list of further data sources, each
`{"name", "dataset_qid", "date_column", "columns": [..], "filters": [{"column", "value"}],
"aggregation": "mean"|"sum"|"last"}`) adds columns from other datasets to the model input;
every benchmark gets ONE generated input file (and a reference file) when it is finalized, and
`benchmark run-spec` returns it (`input_columns`, `covariate_columns`, empty SQL). Use it as it is: a run only
counts when it read exactly that file. Download the files with
the DOIP URLs in `generated_files` of `episerve benchmark show <id>` (`input.url`, `reference.url`; both objects are open and also in CKAN).
A final benchmark also has `generated_files.definition.url`: its frozen definition
(`benchmark-definition.json`), which follows the `benchmark-definition` spec. To check a
downloaded copy, run `episerve-validate benchmark-definition.json` (from `pip install episerve-specs`).
Take `dataset_qid` from `episerve list datasets`, never invent one.

Rules for the writes:
- **`create` and `copy` publish their content at once** and its history is permanent:
  put nothing confidential in a name or description, and do not create trial drafts.
- **`publish` is irreversible** and makes a private draft public. Do it only when the
  request explicitly asks for that draft to be published -- never as a step towards
  something else (e.g. to get past the `409` of a `copy`); report the `409` instead.
  Only the draft's creator can publish it.
- **`delete`** removes a draft from the catalog (the history of a public draft stays
  retrievable). Do it only when the request explicitly asks to delete that draft -- not
  to clean up on your own. Only the creator or an admin can; a benchmark that was ever
  finalized is refused (`409`). It does not ask for confirmation.
- Always run `check` on a draft before `finalize` and stop if it reports
  problems.
- **`finalize` is irreversible**: it pins whatever the lakeFS head is at that
  moment and makes the benchmark immutable. A final benchmark is changed only
  by `copy` (new draft). Only finalize when the request says to.
  Only the **creator** of a draft can finalize it (the account that created or copied it);
  anyone else gets `403` -- report that instead of trying another way.
- `retire` hides the benchmark from the lists and blocks new entries; its
  leaderboard stays readable. Retiring a public draft deletes it. Only when asked. Only the benchmark's creator or an admin can retire it or
  change its draft (`403` otherwise); `add-entry` and `remove-entry` are admin-only.
- A final benchmark is never deleted: removal of an entry and retirement are soft.

## Verifying

Before your final message claims a benchmark call succeeded, confirm the JSON
you saw on stdout (a benchmark list, a leaderboard with entries, an
`entry_id`, a state change from a following `show`). Errors print
`HTTP <code>: <detail>` to stderr and exit non-zero -- quote them. Don't
state leaderboard ranks, scores or "best model" from memory or from a
different `--rank-by` than you ran.
