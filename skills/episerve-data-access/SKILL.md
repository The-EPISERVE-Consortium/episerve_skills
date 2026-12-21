---
name: episerve-data-access
description: Use only when the request explicitly asks to look something up on the live EPISERVE platform -- check platform health, list datasets / models / model runs, read an item's catalog record by QID, read a pathogen card (epidemiological parameters with sources), a scenario card (the start of a simulation) or a publication (bibliographic metadata with keywords), pin a pathogen card, or validate a card file, list an FDO's components, or download a component (latest version). Read-only; changing a pathogen card is episerve-pathogen-card-editing, a scenario card episerve-scenario-card-editing, a publication episerve-publication-editing. Not triggered by default and not implied by EPISERVE_* env vars being present. Starting a model run is episerve-model-runs; benchmarks are episerve-benchmarks.
---

# EPISERVE data access

Query a running EPISERVE deployment through the `episerve` CLI (a static
binary from the `episerve_client` GitHub release), which fronts three
backends: the **API server** (health, catalog listings), the **CKAN catalog** (an item's registered metadata record), and the
**DOIP server's HTTP gateway** (listing and downloading an FDO's components,
latest version only).

Only act if the request explicitly asks for one of these things (wording like
"list the available datasets", "show the record of Q...", "download the
predictions for run Q..."). The mere presence of `EPISERVE_API_URL` etc.
in the environment is not that instruction. If the request doesn't ask, do
nothing in this skill.

## Which skill

This skill is **read-only**. Use it to find and fetch; the other skills act:

| You want to... | Skill |
|---|---|
| Check platform health; list datasets / models / model-runs | **this skill** |
| Get an item's **CKAN catalog record** | **this skill** |
| Read a **pathogen card** (epidemiological parameters of a pathogen, each with its source); validate a card file | **this skill** |
| **Create or change** a pathogen card: add, correct, exclude or review records, publish | **`episerve-pathogen-card-editing`** |
| Read a **scenario card** (pathogen values, population, initial state at t₀); print the pin of a pathogen card | **this skill** |
| **Create or change** a scenario card: write a scenario, upload an edited card, publish | **`episerve-scenario-card-editing`** |
| List or search **publications** (by keyword, year, text); list the keyword vocabulary; read one publication | **this skill** |
| **Add or change** a publication: from a DOI or a file, set its keywords | **`episerve-publication-editing`** |
| List an FDO's components / download a component **at its latest version** | **this skill** -- HTTP, streamed, handles large files |
| **Start a model run** and follow it to its result | **`episerve-model-runs`** |
| List benchmarks, read a leaderboard, add a run to a leaderboard, design a benchmark | **`episerve-benchmarks`** |
| Download a component **at a specific commit**; list an object's **version history**; **write/replace** a component; **invoke** a server-side workflow; `hello`/`list_ops`; purge the manifest cache | **`doip-fdo-access`** -- those exist only over the native DOIP protocol |

If a task needs both (e.g. "list the runs, then fetch run Q...'s output at
commit abc123"), use this skill for the catalog part and `doip-fdo-access`
for the version-pinned fetch.

## Before you start

Check that the CLI is installed and current:

```bash
command -v episerve && episerve --cli-version   # exit 0 = up to date, 1 = a newer release exists, 2 = check failed
```

If `episerve` is not found, or the check reports a newer release, say so in your answer and give the user the
install line below. Do not download or install anything unless the request asks you to.

If the binary is not found (or cannot run) and the user does not want to install it, use
**`episerve-data-access-rest-fallback`**: the same reads with `curl`.

```bash
# Linux (use episerve-client-macos on a Mac); ~/.local/bin must be on PATH
curl -fsSL -o ~/.local/bin/episerve https://github.com/The-EPISERVE-Consortium/episerve_client/releases/latest/download/episerve-client-linux && chmod +x ~/.local/bin/episerve
```

Windows: download `episerve-client-windows.exe` from https://github.com/The-EPISERVE-Consortium/episerve_client/releases/latest, rename it to `episerve.exe` and put it in a folder
on the `PATH`. Then confirm that the variables in the Connection table below are set (`printenv <name>`) and name the missing ones.

## Connection

Expected in the environment -- don't ask for credentials, don't guess a host.
The `episerve` binary reads all of these itself:

| Env var | Meaning |
|---|---|
| `EPISERVE_API_URL` | API-server base URL (`health`, `list`) |
| `EPISERVE_CKAN_URL` | CKAN base URL (`item show`) |
| `EPISERVE_DOIP_URL` | DOIP **HTTP gateway** base URL (`item list-components`, `item download`) |
| `EPISERVE_API_KEY` | Bearer token for the API server. **Daily-rotating** (the api-server issues a token that expires each day). Not needed for the reads in this skill; `episerve-model-runs` and the write commands of `episerve-benchmarks` need it. |

For the public EPISERVE platform the values are:

```bash
export EPISERVE_API_URL=https://api.episerve.zib.de
export EPISERVE_CKAN_URL=https://data.episerve.zib.de
export EPISERVE_DOIP_URL=https://doip.episerve.zib.de
```

`episerve` has no built-in default: without these it tries a placeholder host and fails with a connection error.
The reads in this skill need no login.

If an env var needed for what the request asked is unset or empty, that's a
real failure -- say so explicitly in your final summary rather than silently
skipping the call. An `HTTP 401`/`403` on stderr means the token is missing
or expired -- report it verbatim, don't retry in a loop.

## How to call it

`episerve <command>` prints the result as **JSON on stdout**; a banner and a
`  -> <url>` progress line go to **stderr** (ignore them -- parse stdout
only). Add `--raw` for compact single-line JSON.

```bash
episerve health
episerve list runs                 # or: datasets | models
episerve item show Q1748526042817  # CKAN catalog record
episerve item list-components Q1748526042817
episerve item download Q1748526042817 output/predictions.tsv \
  -o ./predictions.tsv
```

A QID is `Q` followed by digits (13 in practice). Treat it as an opaque string -- never invent one; take it from
prior `list` / `item list-components` output or from the request.

The component id for `item download` is exactly what `item
list-components` returns as `id` -- the FDO `@id` with the leading
`components/` or `#` stripped. A model run's ids look like `output/predictions.tsv` or `input/config.json`; a dataset's
is usually just a file name (e.g. `COVID-19-Faelle_7-Tage-Inzidenz_Bundeslaender.parquet`); a benchmark's are
`input.parquet`, `reference.parquet` and `benchmark-definition.json`; a model's card is `model-card.json`.
Passing the un-stripped `components/...` form gets a 404. Always copy the id
from the listing rather than constructing it.

## Reads

`health`, `list`, `item show`, `item list-components`, `item download`,
`pathogen-card show`, `pathogen-card evidence`, `pathogen-card pin`, `scenario-card show`,
`scenario-card export` and `validate` are
safe whenever the request asks. `item download` writes the file at the `-o`
path (omit `-o` and it streams to stdout -- always use `-o`, pointing at the
output directory the task specifies, or the current directory). After a
download, `ls -la` the file to confirm it arrived with non-zero size. Never
report a file as downloaded without checking.

## Pathogen cards

A pathogen card collects published estimates of epidemiological parameters of one pathogen (incubation period,
serial interval, generation time, reproduction number, ...). Each estimate is a **record** with its source.

```bash
episerve list pathogen-cards                     # cards with a published version; --status draft | all
episerve pathogen-card show Q0591625990785       # whole document + validation result
episerve pathogen-card evidence Q0591625990785 --parameter incubation_period
episerve pathogen-card evidence Q0591625990785 --subtype h3n2
episerve pathogen-card evidence Q0591625990785 --subtype none            # records without a subtype
episerve pathogen-card evidence Q8256210769484 --category severity       # transmission | infection_course | clinical_course | severity
episerve pathogen-card evidence Q0591625990785 --include-excluded        # also records not in use (excluded, superseded)
episerve pathogen-card show Q0591625990785 --release 1.0                  # a published version
episerve pathogen-card show Q0591625990785 --release working              # the card as it is now, unpublished
episerve pathogen-card show Q0591625990785 --commit <commit>              # an exact commit
episerve validate pathogen-card.json --spec pathogen-card                # check a local card file
episerve validate Q6815749968914.fdo.json                                # a metadata record: spec from conformsTo
```

- Cards are published in **versions**: `1.0`, `1.1`, `2.0`. A published version never changes. `show`, `evidence` and
  `model-parameters` read the latest published version that is not withdrawn, and before the first one the card as it
  is now; `--release` reads another one. `releases` lists the versions with their commits, `unpublished_changes` says
  the card was edited after the latest one.
- `list pathogen-cards` shows only cards with a published version by default. Find the others with `--status all`.
  Take the QID from that list, never construct it.
- **Check `status` before you quote a value.** `draft` means it is not a published version and can still change;
  `withdrawn` means this version must not be used (the reason is in `releases`). Say so in your answer. Per record,
  `review` tells whether it was compared with the source (`checked`) or not.
- **To cite a card** give the QID, the version (`card_version`) and that version's `commit` from `releases`.
- `show` returns the document under `card` plus `valid` and `issues`. Warnings in `issues` do not make the
  card invalid. `card.subtypes` lists the subtype ids the card declares, e.g. `h1n1pdm09`, `h3n2`; use one of
  those ids for `--subtype`. An id like `a-unspecified` means pooled estimates that are not specific to a subtype.
- `evidence` hides records with an `excluded_reason` or a `superseded_by` (the same data is in the record it
  names) unless you pass `--include-excluded`; mention it if you used it. Never count a superseded record
  as separate evidence.
- Every parameter belongs to one category, listed in the answer under `categories`: `transmission`
  (reproduction number, offspring distribution, generation time, serial interval, presymptomatic
  transmission), `infection_course` (incubation, latent, infectious period), `clinical_course` (delays and
  stays in hospital and ICU) and `severity` (the risks). Use `--category` for questions like "how severe is
  it" instead of listing parameters yourself.
- Report the value together with its statistic and unit (`summary.mean`, `summary.median`, ... and `unit`),
  the interval in `summary.uncertainty` (with its `level`) or `summary.quantiles`, and the `source` (DOI).
  Different records can disagree; give the range and the sources rather than averaging them yourself.
- Reproduction numbers carry `reproduction_type`: `basic` (R0), `effective` (Rt) or `mixed` (a summary over
  estimates of both kinds, e.g. a review median). A record with `method.study_type: systematic_review` is a
  summary of other studies, not a single study.
- `context` says which group of people a record describes: `age_min`/`age_max` (years; no `age_max` = open
  group such as 80+), `sex`, and `population` (`icu`, `no_icu`, `ventilated`, `not_ventilated`, `died`,
  `survived`). A record without them is about everyone in the study. Always name the group with the value
  ("48% of cases aged 80+ were hospitalised"), and never compare records of different groups as if alike.
- Risks have a fixed denominator: `hospitalisation_risk` and `case_fatality_risk` of cases, `icu_risk`,
  `ventilation_risk` and `hospital_fatality_risk` of hospitalised patients, `icu_fatality_risk` of ICU
  patients, `ventilation_fatality_risk` of ventilated patients. Read the record's `notes` for who was counted.
- To select records by group, pass `--age <years>` (records whose age group contains it; records without an
  age group are left out), `--sex female|male` or `--population <group>` to `evidence`, e.g.
  `episerve pathogen-card evidence Q8256210769484 --parameter hospitalisation_risk --age 85`.
- The answer's `version` is the commit it was read at; pass it to `--commit` to read exactly that state again.
- `validate` sends the file to the API server and prints `valid` and `issues`; it exits non-zero if the file is
  invalid. It does not change anything on the platform. Without `--spec` it uses the spec the file names in
  `conformsTo`, else `fdo` for a metadata record (`@type: DigitalObject`), else `model-card`.

## Scenario cards

A scenario card describes the start of a simulation (t₀): the pathogen with its parameter values, the
population and the initial state. Each value is a record of a pathogen card, pinned to one exact version, or
set by hand with its source. Runs cannot start from a scenario card yet.

```bash
episerve list scenario-cards                     # cards with a published version; --status draft | all
episerve scenario-card show Q2455992909918       # the card + validation, incl. the pinned pathogen card
episerve scenario-card show Q2455992909918 --release 1.0    # a published version; or --commit <commit>
episerve scenario-card model-parameters Q2455992909918       # R0, D_E, D_I and the start for SEIR; or: ... sir
episerve pathogen-card pin Q8256210769484        # {"qid", "commit", "version", "sha256"} of the latest published version
episerve validate scenario-card.json             # a local card file
```

- **Check `status`.** Scenario cards have versions like pathogen cards (see above). `draft` means it is not a published
  version, `withdrawn` that it must not be used; say so. There is no review: a published
  scenario is the author's statement, not a checked one.
- `show` reads the card and checks it against the spec and against the pathogen card it pins
  (`card.pathogen.card`), read at the pinned commit: `pathogen_card_checked` says whether that card could be
  read, `valid` and `issues` give the result. `show` exits with 1 when the card is not valid.
- `scenario-card model-parameters <QID> [sir|seir]` gives what a compartmental model takes from the scenario. Each
  input has a `status`: `ready` (a record of the pinned pathogen card), `ready_manual` (set by hand; an "Assumption:
  ..." source is flagged), `invalid` (read `problems`) or `missing`; `derived` has the rates once `complete` is true.
  A record with only a median is used, with a warning: quote it as a median. `start` gives the population, the
  fractions in each state, `effective_susceptible` (vaccination and protection taken off) and `vaccination`
  (`coverage` and `efficacy`: the protection as one vaccinated share, or null); `not_used` lists what the model
  leaves out (age groups, severity). Nothing is averaged or chosen for you.
- In `card.pathogen.parameters`, `type: record` names a record of the pinned pathogen card; read it with
  `episerve pathogen-card evidence <pinned QID> --commit <pinned commit> --include-excluded` (the scenario uses
  the card at that commit, not the newest). `type: manual` is a value set by hand: report its `source`, and
  call an "Assumption: ..." an assumption, not an estimate.
- `card.population.initial` gives the fraction of the population in each state at t₀ (everyone else is
  susceptible), one number or one per age group of `population.age_groups` (lower bounds).
- `card.scenario.assumptions` lists what the scenario assumes; quote them with any result built on it.

## Publications

A publication is the bibliographic metadata of a paper (title, authors, year, venue, DOI, abstract) with
keywords from a **controlled vocabulary**. Only metadata is stored; there is no PDF and no status.

```bash
episerve publication keywords                          # the allowed keywords: id, labels (en, de), synonyms, broader
episerve publication list                              # all publications
episerve publication list --keyword forecasting        # one topic; repeat --keyword: all must match
episerve publication list --keyword influenza --year 2024 --text müller
episerve publication show Q8468264104633               # the record + validation; --commit <commit> for an old version
```

- Search by **keyword id** from `publication keywords`, not by free words: the vocabulary is what makes the
  query reliable. A broader keyword also finds the publications tagged with a term below it (`forecasting`
  finds `nowcasting`). `--text` searches the title and the authors only.
- `show` prints the catalog fields, the `record` (`publication` with `doi`, `url`, `abstract`; `keywords` as ids)
  and the validation `issues`; it exits with 1 when the record is not valid. Give the DOI as the reference.
- A publication holds no links. The entries that cite it are in the catalog: its page lists them as "Cited by",
  and a citing entry (a pathogen card, a dataset, a model) has a "Related Publications" tab. In the CKAN API these are
  the extras `cited_by` (on the publication) and `cites_publications` (on the citing entry), comma separated
  QIDs, filled by a sync that runs a few minutes after a change and every hour; a link written a moment ago may not be there yet.
- Do not claim a paper is *not* in the catalog from an empty keyword search: it may be tagged with other terms
  or not at all. Search with `--text` as well.

## Reading only part of a large file

Before querying, read the dataset's catalog record: `resources[].table_schema` (JSON text) of a data file
lists its columns with their meaning, allowed values and type in the file (`sourceType`: the publisher's type
where it differs). Filter values must match the type in the file. A file may have no `table_schema`.

For a Parquet (or CSV/TSV) component you often need only some columns or rows. The DOIP HTTP gateway supports
HTTP range requests, so DuckDB can query the file in place and fetch only the bytes it needs, instead of
downloading it whole with `item download`:

```python
# pip install duckdb
import os, duckdb
url = f"{os.environ['EPISERVE_DOIP_URL']}/doip/retrieve/Q6940002821235/forecast.parquet"
print(duckdb.sql(f"""SELECT time, "temperature_2m_mean (°C)" FROM read_parquet('{url}')
                     WHERE time >= '2025-10-19'""").df())
```

- The URL is `$EPISERVE_DOIP_URL/doip/retrieve/<QID>/<component id>`, with the component id exactly as listed by
  `item list-components`. Use `read_csv(...)` for `.tsv` / `.csv`.
- Look at the columns first with `DESCRIBE SELECT * FROM read_parquet('<url>')`. Name the columns you need
  instead of `*` and add a `WHERE` / `LIMIT`: the less you select, the less is read. How much is saved depends
  on how the file is stored; a small file is mostly read whole anyway.
- This needs the `duckdb` Python package. If it is not installed, say so and ask before installing it; otherwise
  fall back to `item download` and filter the local file.
- Restricted datasets answer 401/403 without a signed link; report that.
- Check what you got (row count, first and last date) before you report a result from the subset.

## Verifying

Before your final message claims a platform call succeeded: confirm you saw
the actual result on stdout (a non-empty JSON list, a record, a file on
disk). The `episerve` binary prints `HTTP <code>: <body>` or `Connection
error: ...` to stderr and exits non-zero on failure -- quote that in your
summary, don't fabricate a result and don't silently skip the step.
