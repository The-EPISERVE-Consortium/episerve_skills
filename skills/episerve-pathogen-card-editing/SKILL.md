---
name: episerve-pathogen-card-editing
description: Use only when the request explicitly asks to create or change an EPISERVE pathogen card on the platform -- add records from a publication, correct or exclude a record, mark records as checked, publish or withdraw a card, change its notes, title or subtypes, upload an edited card, or show who changed it. Writes to the live platform. Not triggered by default; reading cards is episerve-data-access.
---

# EPISERVE pathogen cards -- creating and changing them

A pathogen card collects published estimates of epidemiological parameters of one pathogen; each
estimate is a **record** (`ev-0001`, ...) with its source. Reading cards (`list pathogen-cards`,
`pathogen-card show`, `pathogen-card evidence`) is in **`episerve-data-access`**; read that skill for
what the fields mean. This skill changes cards through the `episerve` CLI. The API server applies
the rules, validates and commits; you never edit the files in lakeFS.

Only act if the request explicitly asks for a change. Every command below writes to the live platform,
except those marked as reading and any command run with `--dry-run`.

## Before you start

- `command -v episerve && episerve --cli-version`. If `episerve pathogen-card add-record -h` fails, the client
  is too old: say so and give the install line from `episerve-data-access`. Without the binary, use
  **`episerve-pathogen-card-editing-rest-fallback`**.
- Writes need a login whose user has the right `pathogen-cards`: `episerve login` (the token is saved in
  `./.env`, valid for the day). `HTTP 401` = no or expired token; `HTTP 403` = the user lacks the right. Report
  these verbatim. Don't retry them.
- Take the QID from `episerve list pathogen-cards --status all`; never construct it.

## What the server does on every change

- New records get the next free id; ids are never reused or renumbered. Ids and `review` in your input are ignored.
- A new record, and a record whose content changed, becomes `unchecked`.
- Any change of the card's content (records, review marks, notes, subtypes) makes the card a `draft`: the change is
  not published yet. The published versions stay exactly as they are (`status_changed: "published -> draft"` in the
  answer when it is the first change after a publication). Title, description and licence are not part of a version.
- Only `publish` makes a version: `1.0` first, then `1.1`, or `2.0` with `--major`. It is refused while a record in
  use (neither excluded nor superseded) is unchecked. A published version cannot be changed or deleted, so **ask the
  user whether it is a minor or a major update if the request does not say**, unless it is the first one.
- `withdraw <QID> <version> --reason ...` marks one published version as not to be used. It stays readable. **This
  cannot be undone**; only do it when the request names the version or makes it unambiguous.

Every write prints `qid`, `version` (the new commit), `card_version`, `status`, `status_changed`,
`changed` (the ids touched), `valid`, `issues`, `other_warnings` and `sync`. `issues` holds every error and
the warnings of the card itself and of the records the change touched. `other_warnings` counts the
warnings of all other records; `pathogen-card show` lists them. Records are addressed by their id (`ev-0042`),
not by the row number (`#`) of the catalog page.

## Repeats: supersede, do not delete

Records are never deleted; model runs refer to them by id. If two records report the same estimate from
the same data (a preprint and its journal paper, an interim and a final report, a database import and the
paper it copies), keep the more complete or later one in use and run `supersede <old> --by <kept>`. The
validation warns about probable repeats ("repeats ev-…", "may report the same data as ev-…") in `issues`
when a record is added. Do not act on the warning by yourself: show it to the user and let them decide
between `supersede`, the same `data_group` (estimates that only share data, e.g. rows of one table) or
leaving both. An older estimate is not a repeat just because a newer one exists: other variants,
countries, periods or groups of people stay in use. Superseding is not reviewing: it keeps the review mark.

## Always dry-run first

Run every change with `--dry-run` first, check the answer (and with `--show-card`, the resulting card),
then run it again without `--dry-run`. A dry run writes nothing.

## Commands

```bash
Q=Q8256210769484

# records
episerve pathogen-card add-record $Q record.json --dry-run      # one object or a list
episerve pathogen-card add-record $Q record.json --from-publication 10.1503/cmaj.091807   # source from the catalog
episerve pathogen-card update-record $Q ev-0042 '{"notes": "Table 2, row 3."}'   # merge patch; null removes a field
episerve pathogen-card exclude $Q ev-0042 --reason "pooled over A and B"         # never delete
episerve pathogen-card supersede $Q ev-0012 --by ev-0140         # ev-0140 reports the same data; ev-0012 no longer used
episerve pathogen-card include $Q ev-0042                        # use again (undoes exclude/supersede); becomes unchecked

# review and release
episerve pathogen-card review $Q ev-0136 ev-0137                 # --unchecked takes the mark back
episerve pathogen-card publish $Q                                # refused while a record is unchecked
episerve pathogen-card publish $Q --major                        # 2.0 instead of the next 1.x
episerve pathogen-card withdraw $Q 1.0 --reason "error in ev-0042"

# the card itself
episerve pathogen-card update $Q '{"notes": "..."}'              # pathogen, diseases, notes, display_name, description, license
episerve pathogen-card add-subtype $Q xbb "Omicron XBB"          # rename-subtype keeps the id; remove-subtype only if unused
episerve pathogen-card history $Q [ev-0042]                      # reading (needs a login): who changed what, when

# a new card: the QID comes from the name, which never changes
episerve pathogen-card create card.json --name pathogen-card-measles \
  --display-name "Pathogen card: Measles" --license cc-by --description "..." --dry-run
```

`create` takes the card content (`pathogen`, `diseases`, `subtypes`, `records`, `notes`; spec
`pathogen-card`, see the example `invented-pathogen.json` in `episerve_specs`); it answers `409` if a card
with that name exists.

## Adding the estimates of a publication

1. Read the card (`pathogen-card show`) and check that the paper fits: same species, a parameter and unit of
   the spec, the right denominator for a risk, not already on the card (search for the DOI).
2. Declare any new subtype first (`add-subtype`).
3. Write the records to a file: one record per estimate, one per row of a table by age group, sex or clinical
   group (same `data_group`, the group in `context`). Copy only what the paper states, name the table or page
   in `notes`. Leave unknown values out. For a paper, import it into the catalog first if it is not there
   (`episerve publication import-doi <DOI> --dry-run`, then for real; see `episerve-publication-editing`) and
   add the records with `--from-publication <DOI or QID>`: the server sets `source` (doi, year, title) from the
   publication and replaces any source in the file, and it refuses a paper that is not in the catalog. Give
   `source` by hand (DOI or URL) only for a source that is not a paper. The card then cites the paper: its
   "Related Publications" tab and the paper's "Cited by" fill in a few minutes after the change (the citations sync starts by itself).
4. `add-record ... --dry-run`, read `issues` (warnings point at missing context or a value that does not fit
   the distribution), then add for real.
5. Tell the user which ids were added, that they are unchecked, and whether the card went back to draft.

## Reviewing

Mark a record as `checked` only after comparing it with the source: value, unit, parameter, subtype,
location, dates and sample size. **Do not review records you wrote yourself in this task.** Leave that
to a person, even though the server would accept it. Don't `publish` unless the request says so.

## Editing the whole card in a file

```bash
episerve pathogen-card export $Q -o card.json     # reading: prints "version"
# edit card.json
episerve pathogen-card put $Q card.json --base <version> --dry-run
```

Records without an `id` are new; changed records become unchecked; a missing record is refused (exclude it
instead); `review`, `card` and `conformsTo` in the file are ignored. `HTTP 409` means the card changed since
`<version>`: export again and redo the edit. Don't force it.

## Verifying

Quote the `version` and `changed` of each write. After the sync,
`episerve pathogen-card evidence $Q --include-excluded` shows the records. To see a change at once, use
`--commit <version>`. On failure the CLI prints `HTTP <code>: <body>` on stderr. Quote it; don't claim a change
that was refused.
`HTTP 409` with "uncommitted changes" means someone left files uncommitted in the lakeFS repository; nothing was
written. Report it to the user; it needs an administrator, not a retry.
