---
name: episerve-publication-editing
description: Use only when the request explicitly asks to add or change an EPISERVE publication on the platform -- add a paper from its DOI or from a file, set or change its keywords, upload an edited record, or show who changed it. Writes to the live platform. Not triggered by default; reading and searching publications is episerve-data-access.
---

# EPISERVE publications -- adding and changing them

A publication is the bibliographic metadata of a paper (title, authors, year, venue, DOI, abstract) with
**keywords from a controlled vocabulary**, so that publications on a topic can be found. Only metadata is
stored: no PDF, and no status (a valid publication is simply in the catalog). Reading and searching publications
(`publication list`, `show`, `keywords`) is in **`episerve-data-access`**. This skill changes publications through
the `episerve` CLI. The API server validates and commits; you never edit the files in lakeFS.

Only act if the request explicitly asks for a change. Every command below writes to the live platform, except
those marked as reading and any command run with `--dry-run`.

## Before you start

- `command -v episerve && episerve --cli-version`. If `episerve publication import-doi -h` fails, the client is
  too old (0.1.26 or later is needed): say so and give the install line from `episerve-data-access`. Without the
  binary, use **`episerve-publication-editing-rest-fallback`**.
- Writes need a login whose user has the right `publications`: `episerve login` (the token is saved in `./.env`,
  valid for the day). `HTTP 401` = no or expired token; `HTTP 403` = the user lacks the right. Report these
  verbatim. Don't retry them.
- Take QIDs from `episerve publication list`; never construct them.
- The format is the spec `publication`: read its README and example in `src/episerve_specs/specs/publication/` of
  https://github.com/The-EPISERVE-Consortium/episerve_specs before writing a record by hand.

## What the server does on every change

- The QID comes from `publication-<publication.id>`. The id never changes. With a DOI it is the DOI in lower case
  with every run of other characters replaced by one hyphen (`10.1016/S0140-6736(20)30183-5` becomes
  `10-1016-s0140-6736-20-30183-5`), so **a DOI can be added once**: a second add is `HTTP 409`. Without a DOI the
  server derives the id from the first author, the year and the first words of the title, unless you give
  `publication.id`.
- `conformsTo` and `version` in your file are ignored. A new publication has `version` 0.1.0; it goes up by a
  patch step on `set-keywords` and by a minor step on `put`.
- The server writes the metadata record: the catalog title (the paper's title), the introduction (authors, year,
  venue, DOI) and the licence (default `cc-zero`, for the metadata).
- Every keyword must be an id of the controlled vocabulary. An unknown one is refused with `HTTP 422`; the issue
  names close matches (also by synonym). **Never invent a keyword and never add it to the vocabulary yourself**:
  a new term is a new release of episerve_specs, which only the user decides.
- An invalid result is refused with `HTTP 422` and the issues. **Nothing is written.**
- One lakeFS commit per change, with the user's name. The catalog sync is started at once, so the page shows the
  change within about a minute.

Every write prints `qid`, `version` (the new commit), `record_version`, `operation`, `valid`, `issues` (warnings)
and `sync`.

## Always dry-run first

Run every change with `--dry-run` first, check the answer (with `--show-record`, the resulting record too), then
run it again without `--dry-run`. A dry run writes nothing.

## Adding a publication

1. **Get the keywords.** `episerve publication keywords` (reading) lists the ids, with labels in English and
   German, synonyms and broader terms. Choose those that fit the paper's topic, at most six, and tell the user
   why for each. Do not stretch a term to fit; when none fits, say so and tag with the closest, or none.
2. **From a DOI** (the usual case): `episerve publication import-doi <doi> --keyword a --keyword b --dry-run`.
   The title, authors, year, venue and type come from Crossref; the abstract too, or from PubMed when Crossref has none (if neither does, add it afterwards with `publication set`). When Crossref does not know the DOI, PubMed supplies the whole record; the refusal (`HTTP 422`) then names both sources. A `https://doi.org/` link is accepted.
   Check them against what the user gave you. If Crossref lacks the title, authors or year the command is refused
   (`HTTP 422`): use a file. `HTTP 502` means Crossref or the storage could not be reached: report it, try later.
3. **From a file**, for a paper without a DOI or to correct Crossref's data: write `paper.json` with the
   `publication` block (`title`, `authors` as `[{"name": "Family, Given"}]`, `year`; optional `type`, `venue`,
   `doi` as `10.xxxx/yyyy`, `url`, `abstract`, author `orcid`), run `episerve validate` on a full record if you
   like, then `episerve publication add paper.json --keyword a --dry-run`. Copy the facts from the paper; do not
   guess an author, a year or a DOI.
4. Fix every error, then run it for real. Tell the user the QID, the version and the keywords used.

## Commands

```bash
P=Q8468264104633

episerve publication keywords                                   # reading: the vocabulary
episerve publication import-doi 10.1016/S0140-6736(20)30183-5 --keyword sars-cov-2 --dry-run
episerve publication add paper.json --keyword influenza --dry-run
episerve publication set-keywords $P influenza forecasting --dry-run   # replaces; none removes all
episerve publication export $P -o paper.json                    # reading: prints "version"
episerve publication put $P paper.json --base <version> --dry-run
episerve publication delete $P --dry-run                        # remove it; refused while entries cite it
episerve publication history $P                                 # reading (needs a login)
```

## Who cites a publication

A publication holds no links. A pathogen card cites it through the `source.doi` of its records (add them with
`episerve pathogen-card add-record ... --from-publication <DOI>`, see `episerve-pathogen-card-editing`); other
resources cite it through `profile.citation` (a list of DOIs) in their FDO. The catalog page of the publication
lists them as "Cited by" a few minutes after the change (the citations sync). Don't try to add links to the publication.

## Removing a publication

Only when the user asks for it. Run `episerve publication delete $P --dry-run` first and show the answer, then
run it without `--dry-run`. It is refused with `HTTP 409` while catalog entries cite the publication (the message
names them): report that, don't use `--force` on your own, because a pathogen card that still cites the paper
would list it as "not in the catalog yet". The old versions stay in the lakeFS history, and the catalog entry
disappears with the sync that the delete starts.

## Changing a publication

For keywords use `set-keywords`: it **replaces** the list, so give every keyword the publication should have,
not only the new one (`episerve publication show $P` prints the current ones first). For the abstract use
`episerve publication set $P --abstract-file abstract.txt` (or `--abstract "text"`, `--remove-abstract`; client 0.1.29
or later; add `--dry-run` first). To change anything else, export, edit the file, and `put` it with the version `export` printed. `publication.id` cannot change.
`HTTP 409` means the publication changed since `<version>`: export again and redo the edit; don't force it.

## Verifying

Quote the `version` of each write. After the sync, `episerve publication show $P` prints the record with
`issues`; it exits with 1 when the record is not valid. To see a change at once, use `--commit <version>`. On
failure the CLI prints `HTTP <code>: <body>` on stderr. Quote it; don't claim a change that was refused.
`HTTP 409` with "uncommitted changes" means someone left files uncommitted in the lakeFS repository; nothing was
written. Report it; it needs an administrator, not a retry.
