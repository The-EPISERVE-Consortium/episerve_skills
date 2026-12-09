---
name: episerve-publication-editing-rest-fallback
description: Use only when the request explicitly asks to add or change an EPISERVE publication (add a paper from its DOI or a file, set its keywords, upload an edited record, delete it, show its history) AND the `episerve` CLI is not installed or the user does not want to install it. Same as episerve-publication-editing, done with curl against the REST API. Writes to the live platform. Not triggered by default.
---

# EPISERVE publications, changing them: REST fallback

This skill does the same job as `episerve-publication-editing` with `curl` and `jq` instead of the `episerve`
binary. Read that skill for the rules: what the server does on every change, how to choose keywords (only ids
of the vocabulary, never invented), dry-run first. Use this one **only** if `command -v episerve` finds nothing,
or the user declined to install it. Only act if the request explicitly asks for a change.

```bash
API=${EPISERVE_API_URL:-https://api.episerve.zib.de}
P=Q8468264104633
```

Schema and try-it-out: `$API/docs`.

## Token

Writes need a personal token of a user with the right `publications`, valid for one day. Get it as in
`episerve-model-runs-rest-fallback`, or use `$EPISERVE_API_KEY` if it is set.

```bash
AUTH=(-H "Authorization: Bearer $EPISERVE_API_KEY")
JSON=(-H "Content-Type: application/json")
```

## Calls

Every write takes `?dry_run=true`: the server validates, writes nothing, and the answer also contains `record` and
`fdo`. Errors: 401/403 (token or right), 404 (unknown publication), 409 (the publication changed since `base`, one
with that id or DOI exists, or the repository has uncommitted changes), 422 (refused; nothing written;
`detail.issues` lists the validation errors), 502 (Crossref or the storage unreachable).

| CLI | curl |
|---|---|
| `publication keywords` | `curl -fsS $API/publications/keywords` (reading) |
| `publication list --keyword K` | `curl -fsS "$API/publications?keyword=K&year=2024&q=text"` (reading; repeat `keyword`) |
| `publication show $P` | `curl -fsS $API/publications/$P` (reading) |
| `import-doi DOI --keyword K` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST "$API/publications/import-doi?dry_run=true" -d '{"doi":"10.…","keywords":["K"]}'` |
| `add paper.json --keyword K` | `jq -n --slurpfile p paper.json '{publication:$p[0], keywords:["K"], license:"cc-zero"}' \| curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST "$API/publications?dry_run=true" -d @-` |
| `set-keywords $P a b` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PUT "$API/publications/$P/keywords?dry_run=true" -d '{"keywords":["a","b"]}'` (replaces; `[]` removes all; optional `&base=<version>`) |
| `export $P -o paper.json` | `curl -fsS $API/publications/$P/document > doc.json; jq .record doc.json > paper.json; jq -r .version doc.json` (reading) |
| `put $P paper.json --base V` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PUT "$API/publications/$P/document?base=V&dry_run=true" -d @paper.json` |
| `set $P --abstract-file abstract.txt` | `curl -fsS $API/publications/$P/document > doc.json; V=$(jq -r .version doc.json); jq --rawfile a abstract.txt '.record \| .publication.abstract = ($a \| rtrimstr("\n"))' doc.json \| curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PUT "$API/publications/$P/document?base=$V&dry_run=true" -d @-` (`--remove-abstract`: use `.record \| del(.publication.abstract)`; the `base` makes a change since the read a `409`) |
| `delete $P [--force]` | `curl -fsS "${AUTH[@]}" -X DELETE "$API/publications/$P?dry_run=true"` (add `&force=true` only when the user says so; `409` names the entries that cite it) |
| `history $P` | `curl -fsS "${AUTH[@]}" $API/publications/$P/history` |

`-f` hides the error body. To see why a call was refused, use `-sS -w '\n%{http_code}\n'` instead of `-fsS`
and quote the body.

A publication holds no links: pathogen cards cite it through the `source.doi` of their records (the add-records
call takes `?from_publication=<DOI or QID>`, see `episerve-pathogen-card-editing-rest-fallback`), and the
catalog lists them as "Cited by" a few minutes after the change (the citations sync).
