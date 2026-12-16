---
name: episerve-scenario-card-editing-rest-fallback
description: Use only when the request explicitly asks to create or change an EPISERVE scenario card (write a scenario, pin a pathogen card, upload an edited card, change its title, publish or withdraw it, show its history) AND the `episerve` CLI is not installed or the user does not want to install it. Same as episerve-scenario-card-editing, done with curl against the REST API. Writes to the live platform. Not triggered by default.
---

# EPISERVE scenario cards, changing them: REST fallback

This skill does the same job as `episerve-scenario-card-editing` with `curl`, `jq` and `sha256sum` instead of
the `episerve` binary. Read that skill for the rules: what the server does on every change, how to choose
records, dry-run first, and never publish unless asked. Use this one **only** if `command -v episerve` finds
nothing, or the user declined to install it. Only act if the request explicitly asks for a change.

```bash
API=${EPISERVE_API_URL:-https://api.episerve.zib.de}
DOIP=${EPISERVE_DOIP_URL:-https://doip.episerve.zib.de}
S=Q2455992909918
```

Schema and try-it-out: `$API/docs`.

## Token

Writes need a personal token of a user with the right `scenario-cards`, valid for one day. Get it as in
`episerve-model-runs-rest-fallback`, or use `$EPISERVE_API_KEY` if it is set.

```bash
AUTH=(-H "Authorization: Bearer $EPISERVE_API_KEY")
JSON=(-H "Content-Type: application/json")
```

## Pinning a pathogen card (reading, no token)

For a **published version** (needed to publish the scenario) take QID, `commit`, `version` and `sha256` from the
pathogen card's versions: `curl -fsS $API/pathogen-cards/$P | jq '.releases'`, using an entry without `withdrawn`.
The commands below pin an unpublished state, without a version.

```bash
P=Q8256210769484
C=$(curl -fsS "$DOIP/doip/versions/$P?limit=1" | jq -r '.versions[0].commit_id')
H=$(curl -fsS "$DOIP/doip/retrieve/$P/pathogen-card.json?version=$C" | sha256sum | cut -d' ' -f1)
jq -n --arg q $P --arg c $C --arg h $H '{qid:$q, commit:$c, sha256:$h}'   # goes under pathogen.card
```

Hash the bytes exactly as served (no `jq` in between), or the checksum will not match.

## Calls

Every write takes `?dry_run=true`: the server validates, writes nothing, and the answer also contains `card` and
`fdo`. Errors: 401/403 (token or right), 404 (unknown card), 409 (the card changed since `base`, a card with that
id exists, or the repository has uncommitted changes), 422 (refused; nothing written; `detail.issues` lists the
validation errors).

| CLI | curl |
|---|---|
| `scenario-card show $S` | `curl -fsS $API/scenario-cards/$S` (reading) |
| `create card.json --display-name T` | `jq -n --slurpfile c card.json '{display_name:"Scenario card: …", description:"…", license:"cc-zero", card:$c[0]}' \| curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST "$API/scenario-cards?dry_run=true" -d @-` |
| `export $S -o card.json` | `curl -fsS $API/scenario-cards/$S/document > doc.json; jq .card doc.json > card.json; jq -r .version doc.json` (reading) |
| `put $S card.json --base V` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PUT "$API/scenario-cards/$S/document?base=V&dry_run=true" -d @card.json` |
| `update $S FIELDS` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X PATCH $API/scenario-cards/$S -d '{"description":"…"}'` |
| `pdf $S report.pdf --title T` | `curl -fsS "${AUTH[@]}" -H 'Content-Type: application/pdf' -X PUT "$API/scenario-cards/$S/pdf?title=T&dry_run=true" --data-binary @report.pdf` |
| `pdf-get $S -o report.pdf` | `curl -fsS $API/scenario-cards/$S/pdf -o report.pdf` (reading) |
| `pdf-remove $S` | `curl -fsS "${AUTH[@]}" -X DELETE $API/scenario-cards/$S/pdf` |
| `publish $S` (`--major`: add `?bump=major`) | `curl -fsS "${AUTH[@]}" -X POST $API/scenario-cards/$S/publish` |
| `withdraw $S 1.0 --reason R` | `curl -fsS "${AUTH[@]}" "${JSON[@]}" -X POST $API/scenario-cards/$S/withdraw -d '{"version":"1.0","reason":"…"}'` |
| `history $S` | `curl -fsS "${AUTH[@]}" $API/scenario-cards/$S/history` |

`update` also takes `?base=<version>` and is then refused with 409 if the card changed since that version.

`-f` hides the error body. To see why a call was refused, use `-sS -w '\n%{http_code}\n'` instead of `-fsS`
and quote the body.
