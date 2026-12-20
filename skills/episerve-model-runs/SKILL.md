---
name: episerve-model-runs
description: Use only when the request explicitly asks to start a forecast model run on the live EPISERVE platform, or to check on a model run's status or fetch its result. Starting a run consumes cluster resources and cannot be undone. Not triggered by default. For listing datasets/models and downloading files use episerve-data-access; for scoring a run against a benchmark use episerve-benchmarks.
---

# EPISERVE model runs

Start a forecast model on the platform and follow it to its result, through
the `episerve` CLI (same binary, connection variables and token as
`episerve-data-access`; read that skill for `list`, `item` and the variables).
Starting a run needs a personal `EPISERVE_API_KEY` (valid for one day) of a user with the right `runs`.
In the task runner it is already set. If a write answers `401`, the token is missing or expired; if `403`,
the user lacks the right `runs`. Report that instead of guessing.

Only act if the request explicitly asks to start a run (wording like "trigger
a model run for ...", "forecast X with the timesfm model") or to check or
fetch an existing one. If it doesn't, do nothing in this skill.

## Before you start

This skill needs the `episerve` CLI. Check it with `command -v episerve && episerve --cli-version` (exit 0 = up to
date, 1 = a newer release exists, 2 = check failed). If it is missing or outdated, say so and give the user the
install line from `episerve-data-access` ("Before you start"); do not install anything unless the request asks you to.
If the binary is not found and the user does not want to install it, use **`episerve-model-runs-rest-fallback`**
(the same steps with `curl`).

## Login (needed for writes)

Writes need a personal token that expires after one day. Get it with `episerve login` (the account's email and
password, from `EPISERVE_USERNAME` / `EPISERVE_PASSWORD` or the flags `-u` / `-p`); it saves the token as
`EPISERVE_API_KEY` in `./.env`, which `episerve` reads. `episerve login status` shows when it expires. In the task
runner the token is already set. If there are no credentials, say so; do not guess them.

## Find the pieces first

```bash
episerve list models      # model_image / tag of the registered models
episerve list datasets    # dataset QIDs and their DOIP links
```

Take the model image and the input from these listings -- never invent a QID
or an image name. Each model lists its parameters in `parameters`, a JSON
Schema of the config (`properties` with `type`, `minimum` / `maximum`, `enum`,
`default`, `description`; `required`); see "The config" below. `inputs` and
`outputs` describe the files and columns the model reads and writes. To run on a **benchmark's** pinned data, take the input and
SQL from `episerve benchmark run-spec <id>` instead (see
`episerve-benchmarks`) and keep them unchanged.

## Prepare the request -- not a run

`episerve run write-config` writes the request file that `run start` takes. It
starts nothing, changes nothing on the platform and needs no login, so it is
safe to run without the explicit go-ahead a start needs. An agent has no
terminal, so pass every value as an option (it names the missing one and stops
instead of asking):

```bash
episerve run write-config --model <model QID or name> \
  --input 'input.parquet=<lakefs:// URI or DOIP retrieve URL>' \
  --sql 'input.parquet=SELECT ... FROM df WHERE ...' \
  --config '{"history_length": 512, "prediction_length": 182}' \
  -o params.json
```

`--input <file name>=<address>` repeats for more files (`config.json` is reserved: it is the model's own settings; a DOIP address must be on the host the platform lists for its datasets, or pass `--allow-unverified-host`; a file name with spaces, `%` or `#` cannot be used); `--sql` pairs by file
name (leave it out for no query). The config is checked against the model card;
`valid: null` (no declared parameters) is written with a warning. The input
files are **not** checked -- columns and format stay yours to verify. An
address without `?version=` is not pinned in the file; the runner tries to pin
it at the start. Then `episerve run start params.json` (below). With a
benchmark: `episerve run write-config --from-spec spec.json --model <QID>
--config '{...}' -o params.json`.

When supported by both the client and API, run:

```bash
episerve run start params.json --dry-run
```

This checks the request and run permission without scheduling a job. It
needs a login with the `runs` right. An unchecked model config exits non-zero;
inspect the warnings. It does not check the input data, image or execution.

## Start a run -- the one write

Treat this like opening a PR: **only** if the request explicitly says to
trigger / start / launch a model run. It consumes real Kubernetes cluster
resources and cannot be undone -- never fire one speculatively or
"to test that it works".

```bash
episerve run start '{
  "model_image": "ghcr.io/the-episerve-consortium/model__prediction__generic__timesfm",
  "model_tag": "latest",
  "input_data_files": [["<lakefs:// URI or DOIP retrieve URL>", "input.parquet"]],
  "config": {"history_length": 512, "prediction_length": 182},
  "data_transformation_sql": ["SELECT ... FROM df WHERE ..."]
}'
```

(the argument is an inline JSON string or a path to a JSON file). `model_image`,
`input_data_files` (a list of `[source_uri, target_filename]` pairs), and `config`
(a JSON object -- the API serializes it to `config_json` for the flow) are
required; `model_tag` and `data_transformation_sql` are optional.

### The config

`config` must contain **every parameter listed in the model's `parameters.required`**
(they have no default), each with its declared `type` and within its `minimum` /
`maximum` (or one of its `enum` values). Optional parameters take their `default`
when left out. With `additionalProperties: false`, any other key is an error, so
spell the names exactly. `parameters.rules` lists, in words, constraints between
parameters and the data that you must keep too. Read them before building the request:

```bash
episerve --raw list models      # find the model, read its parameters
```

Typical generic forecast models require `history_length` (rows of context) and
`prediction_length`; others use different names (e.g. `horizon_weeks`), so don't
assume. `episerve benchmark run-spec` fills only `prediction_length` and
`prediction_offset` -- add the model's other required keys yourself (for
`history_length` the number of rows in the input after the transformation SQL).

**Check the config before starting the run.** This starts nothing and is safe to
repeat:

```bash
episerve check-config <model name or QID> '{"history_length": 512, "prediction_length": 182}'
```

It prints `valid`, the `problems` (one per violated rule, the parameter first) and
`config` with the defaults filled in; the exit code is 1 when the config is
invalid. Fix every problem and check again until `valid` is `true`. `valid: null`
means the model's card declares no parameters, so nothing could be checked. An
older `episerve` without this command: `curl -fsS -X POST
$EPISERVE_API_URL/models/<model>/check-config -H 'Content-Type: application/json'
-d '{"config": {...}}'`.

`run start` runs the same check and rejects a bad config with `422`,
listing every violation (`Invalid model config: ...`). The model container
checks its config too and fails the run a few seconds after the start (for
example `config.json missing required key: '<name>'`) when the API could not
check it.

It returns `202` with a `run_id` (the Prefect flow-run UUID). Confirm a real
`run_id` came back (not an error) before claiming success, and state it
plainly. `401`/`403` means the token is missing or expired -- report it, don't
retry in a loop.

## Follow it

The run appears in the catalog under its run **QID** only after it finishes,
which takes about a minute after completion. Until then it is not
findable by QID; `run start`'s `run_id` is a different identifier.

```bash
episerve list runs          # all runs with status, timestamps, input/output files
episerve run show Q<qid>    # status, timestamps, computation time, in/outputs of one run
```

Don't poll in a tight loop; if the run isn't listed yet, say so and check
again later. A run is registered when it ends, **whatever its outcome**: a
failed run appears in `list runs` with status `failed` (and only `success` runs
can be added to a benchmark). If a run's status is not `success`, report the
status as shown -- don't guess a cause; the reason is in the run's
`output/run.log`, which you can download with `item download`.

## Fetch the result

```bash
episerve item list-components Q<qid>
episerve item download Q<qid> output/predictions.tsv -o ./predictions.tsv
```

(component ids and download behaviour as in `episerve-data-access`). `ls -la`
the file to confirm it arrived with non-zero size before reporting it.

## Verifying

Before your final message claims a run was started: you saw a real `run_id`
on stdout. Before it claims a run finished or a result exists: you saw the
`success` status from `list runs` / `run show` and the file on disk. Errors
print `HTTP <code>: <body>` or `Connection error: ...` to stderr and exit
non-zero -- quote them, don't fabricate a result.
