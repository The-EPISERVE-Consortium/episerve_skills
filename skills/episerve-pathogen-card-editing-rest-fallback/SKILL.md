---
name: episerve-pathogen-card-editing-rest-fallback
description: Use only when the request explicitly asks to create or change an EPISERVE pathogen card (add, correct, exclude or review records, publish or withdraw, change notes or subtypes, upload an edited card, show its history) AND the `episerve` CLI is not installed or the user does not want to install it. Same as episerve-pathogen-card-editing, done with curl against the REST API. Writes to the live platform. Not triggered by default.
---

# EPISERVE pathogen cards, changing them: REST fallback

This skill does the same job as `episerve-pathogen-card-editing` with `curl` and `jq` instead of the
`episerve` binary. Read that skill for the rules: what the server does on every change, dry-run first, and
never review your own records. Use this one **only** if `command -v episerve` finds nothing, or the user
declined to install it. Only act if the request explicitly asks for a change.

```bash
API=${EPISERVE_API_URL:-https://api.episerve.zib.de}
Q=Q8256210769484
```

Schema and try-it-out: `$API/docs`.

## Token

Writes need a personal token of a user with the right `pathogen-cards`, valid for one day. Get it as in
`episerve-model-runs-rest-fallback`, or use `$EPISERVE_API_KEY` if it is set.

```bash
AUTH=(-H "Authorization: Bearer $EPISERVE_API_KEY")
JSON=(-H "Content-Type: application/json")
```

## Calls

Every write takes `?dry_run=true`: the server validates, writes nothing, and the answer also contains `card` and
`fdo`. Errors: 401/403 (token or right), 404 (unknown card, record or subtype), 409 (the card changed since
`base`, the card exists already, or the repository has uncommitted changes), 422 (refused; nothing written; `detail.issues` lists validation errors).

| CLI | curl |
|---|---|
| `add-record $Q record.json` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST "$API/pathogen-cards/$Q/records?dry_run=true" -d @record.json` |
| `add-record $Q record.json --from-publication DOI` | the same call with `?from_publication=<DOI or QID>` (and `dry_run=true`): the server sets `source` of every record from that publication of the catalog; 404 when it is not there (add it first, see `episerve-publication-editing-rest-fallback`) |
| `update-record $Q ev-0042 PATCH` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PATCH $API/pathogen-cards/$Q/records/ev-0042 -d '{"notes":"…"}'` |
| `exclude $Q ev-0042 --reason R` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST $API/pathogen-cards/$Q/records/ev-0042/exclude -d '{"reason":"…"}'` |
| `supersede $Q ev-0012 --by ev-0140` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST $API/pathogen-cards/$Q/records/ev-0012/supersede -d '{"by":"ev-0140"}'` |
| `include $Q ev-0042` | `curl -fsS "${AUTH[@]}" -X POST $API/pathogen-cards/$Q/records/ev-0042/include` |
| `review $Q ev-0136 ev-0137` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST $API/pathogen-cards/$Q/review -d '{"records":["ev-0136","ev-0137"],"result":"checked"}'` |
| `publish $Q` (`--major`: add `?bump=major`) | `curl -fsS "${AUTH[@]}" -X POST $API/pathogen-cards/$Q/publish` |
| `withdraw $Q 1.0 --reason R` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST $API/pathogen-cards/$Q/withdraw -d '{"version":"1.0","reason":"…"}'` |
| `update $Q FIELDS` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PATCH $API/pathogen-cards/$Q -d '{"notes":"…"}'` |
| `add-subtype $Q ID NAME` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST $API/pathogen-cards/$Q/subtypes -d '{"id":"xbb","name":"Omicron XBB"}'` |
| `rename-subtype $Q ID NAME` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PATCH $API/pathogen-cards/$Q/subtypes/xbb -d '{"name":"…"}'` |
| `remove-subtype $Q ID` | `curl -fsS "${AUTH[@]}" -X DELETE $API/pathogen-cards/$Q/subtypes/xbb` |
| `export $Q -o card.json` | `curl -fsS $API/pathogen-cards/$Q/document > doc.json; jq .card doc.json > card.json; jq -r .version doc.json` |
| `put $Q card.json --base V` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PUT "$API/pathogen-cards/$Q/document?base=V" -d @card.json` |
| `history $Q [ev-0042]` | `curl -fsS "${AUTH[@]}" "$API/pathogen-cards/$Q/history?record=ev-0042"` |
| `create card.json --name …` | `jq -n --slurpfile c card.json '{name:"pathogen-card-measles", display_name:"Pathogen card: Measles", description:"…", license:"cc-by", card:$c[0]}' \| curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST "$API/pathogen-cards?dry_run=true" -d @-` |

`update-record`, `review` and `update` also take `?base=<version>`. They are then refused with 409 if
the named record (or, for `update`, the card) changed since that version.

`-f` hides the error body. To see why a call was refused, use `-sS -w '\n%{http_code}\n'` instead of
`-fsS` and quote the body.
