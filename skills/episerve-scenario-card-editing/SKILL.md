---
name: episerve-scenario-card-editing
description: Use only when the request explicitly asks to create or change an EPISERVE scenario card on the platform -- write a new scenario (pathogen values, population, initial state), pin a pathogen card, upload an edited card, change its title or description, publish or withdraw it, or show who changed it. Writes to the live platform. Not triggered by default; reading scenario cards is episerve-data-access.
---

# EPISERVE scenario cards -- creating and changing them

A scenario card describes the start of a simulation (t₀): the pathogen with its parameter values, the
population and the initial state. Each value is a **record of a pathogen card**, pinned to one exact
version, or **set by hand** with its source. Reading cards (`list scenario-cards`, `scenario-card show`)
and pathogen cards is in **`episerve-data-access`**. This skill changes scenario cards through the `episerve`
CLI. The API server validates and commits; you never edit the files in lakeFS.

Only act if the request explicitly asks for a change. Every command below writes to the live platform,
except those marked as reading and any command run with `--dry-run`.

## Before you start

- `command -v episerve && episerve --cli-version`. If `episerve scenario-card create -h` fails, the client is
  too old: say so and give the install line from `episerve-data-access`. Without
  the binary, use **`episerve-scenario-card-editing-rest-fallback`**.
- Writes need a login whose user has the right `scenario-cards`: `episerve login` (the token is saved in
  `./.env`, valid for the day). `HTTP 401` = no or expired token; `HTTP 403` = the user lacks the right. Report
  these verbatim. Don't retry them.
- Take QIDs from `episerve list scenario-cards --status all` and `episerve list pathogen-cards --status all`;
  never construct them.
- The format is the spec `scenario-card`: read its README and the examples
  (`covid-delta-homogeneous-1m.json` with a pathogen card, `berlin-omicron-2022-08.json` without) in
  `src/episerve_specs/specs/scenario_card/` of
  https://github.com/The-EPISERVE-Consortium/episerve_specs before writing a card.

## What the server does on every change

- The QID comes from `scenario-card-<scenario.id>`. `scenario.id` (lower case with hyphens) never changes; a
  different scenario is a new card.
- A new card is a `draft`. `conformsTo` and `card` (status, version) in your file are ignored. A change of the card or
  its PDF makes it a `draft`; the published versions stay as they are.
- Only `publish` makes a version: `1.0` first, then `1.1`, or `2.0` with `--major`. There is no review, the author
  decides. A scenario is published only if its pin names a published, not withdrawn version of the pathogen card. A
  published version cannot be changed or deleted.
- `withdraw <QID> <version> --reason ...` marks one published version as not to be used. **This cannot be undone.**
- The server writes the metadata record: title, description, licence (default `cc-zero`), and the pinned
  pathogen card as the source in its provenance, so the lineage shows it.
- Before every commit the card is validated against the spec and against the pinned pathogen card, read at
  the pinned commit: the card must be there with the pinned SHA-256, and each record the scenario names must
  exist, be about the parameter it fills and fit the scenario's subtype. An invalid result is refused with
  `HTTP 422` and the issues. **Nothing is written.** Pinning a draft pathogen card, or an excluded or
  superseded record, is a warning.
- One lakeFS commit per change, with the user's name. The catalog sync is started at once, so the page shows
  the change within about a minute.

Every write prints `qid`, `version` (the new commit), `card_version`, `status`, `status_changed`, `operation`,
`valid`, `issues` (warnings) and `sync`.

## Always dry-run first

Run every change with `--dry-run` first, check the answer (and with `--show-card`, the resulting card and
record), then run it again without `--dry-run`. A dry run writes nothing.

## Writing a scenario

1. **Pin the pathogen card.** `episerve pathogen-card pin <QID>` (reading) prints `{"qid", "commit", "version", "sha256"}`
   for the newest version; put it under `pathogen.card` unchanged. Never type or edit the commit or the
   checksum. `pin` takes the latest published version (`--release 1.0` for another one). A card that was never
   published is pinned without a `version`; the scenario can be drafted with it but not published.
2. **Choose the records.** `episerve pathogen-card evidence <QID> --subtype <id> --parameter <p>` (reading). Take
   only records in use (not excluded or superseded) that fit the scenario's subtype, and name each by id:
   `{"type": "record", "record": "ev-0126"}`. When several fit, do not choose silently: name the candidates
   and ask, or say which you took and why.
3. **Set the rest by hand** only where the card has no fitting record:
   `{"type": "manual", "unit": "days", "summary": {"mean": 6.0}, "source": "..."}`. Give the citation, or
   `"Assumption: <reason>"`. `reproduction_number` also needs `reproduction_type`. Never present an
   assumption as an estimate.
4. **Population and initial state.** `population.count`; optional `age_groups` (lower bounds) with
   `age_shares`; `initial`: the fraction of the population in each state other than susceptible at t₀
   (`exposed`, `infectious`, `recovered`, `hospitalised`, `dead`), one number or one per age group.
   Optional `protection` (`infection`, `severe_disease`): the average reduction in risk
   of the people still susceptible, from vaccination and past infection, one number or one per age group.
   Optional `vaccination`: `status`, a list of levels (`name`, `coverage`, `effectiveness`
   with `infection` and/or `severe_disease`; optional `vaccine`), plus `as_of` and `source`. Each person counts at
   their highest level; coverage sums to at most 1 per age group. Give it when you know the coverage: `protection`
   follows as Σ coverage × effectiveness, and a `protection` that differs by more than 0.01 is a warning.
   If the source gives incidence, not prevalence, or counts by single year of age, convert them as in the
   appendix "Fill in the population and the initial state" of the playbook "How to create a scenario card"
   (infectious fraction = new infections per day × infectious period ÷ population), and write the
   derivation into `scenario.assumptions`.
5. **Scenario.** `id`, `name`, `description`, `start_date`; optional `data_cutoff`, `purpose`, `location`
   (`ags`, `nuts` or `iso3166` code). List every assumption as a sentence in `scenario.assumptions`
   ("No interventions after the start.").
6. `episerve validate card.json` (reading), then `create ... --dry-run`, fix every error, then create for real.
7. **A PDF, only if the user has one**: a human readable text about the scenario, written
   elsewhere. After creating the card, `episerve scenario-card pdf $S report.pdf --title "…" --dry-run`, then for
   real. The card then names it in `scenario.document`. It is informal: not pinned, not compared with the card, so
   it can drift away from it, and the author is responsible for keeping them in step; say so to the user. Do not
   write or generate the PDF yourself, and do not put it in the card instead of the assumptions.
8. Tell the user the QID, the version, which values are records and which are set by hand, and that the card
   is a draft. **Do not publish** unless the request says so.

Without a pathogen card, write `pathogen.name`, `ncbi_taxon` and `disease_icd11` instead of `pathogen.card`,
and set every value by hand. Look up the NCBI Taxonomy ID; do not guess it.

## Commands

```bash
S=Q2455992909918

episerve pathogen-card pin Q8256210769484                       # reading: the pin for pathogen.card
episerve scenario-card create card.json \
  --display-name "Scenario card: SARS-CoV-2 Delta, one million" --description "..." --dry-run
episerve scenario-card export $S -o card.json                   # reading: prints "version"
episerve scenario-card put $S card.json --base <version> --dry-run
episerve scenario-card update $S '{"description": "..."}'       # display_name, description, license
episerve scenario-card pdf $S report.pdf --title "Scenario report"   # attach or replace the PDF (at most 20 MiB)
episerve scenario-card pdf-get $S -o report.pdf                  # reading
episerve scenario-card pdf-remove $S
episerve scenario-card publish $S
episerve scenario-card withdraw $S 1.0 --reason "wrong population"
episerve scenario-card history $S                               # reading (needs a login)
```

`create` answers `409` if a card with that `scenario.id` exists: change that card instead, or choose another id.

## Changing a card

Export, edit the file, `put` it with the version `export` printed. `scenario.id` cannot change. `HTTP 409`
means the card changed since `<version>`: export again and redo the edit; don't force it. To move to a newer
version of the pathogen card, pin it again and check with `evidence` that every named record still exists and
fits before you `put` the card.

## Verifying

Quote the `version` of each write. After the sync, `episerve scenario-card show $S` prints the card with
`valid`, `issues` and `pathogen_card_checked`; it exits with 1 when the card is not valid. To see a change at
once, use `--commit <version>`. On failure the CLI prints `HTTP <code>: <body>` on stderr. Quote it; don't
claim a change that was refused. `HTTP 409` with "uncommitted changes" means someone left files uncommitted in
the lakeFS repository; nothing was written. Report it; it needs an administrator, not a retry.
