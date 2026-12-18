# n8n Amazon Account Health Alerts

An [n8n](https://n8n.io) workflow that checks the **account health of Amazon seller accounts** every morning and posts to **Slack only when something critical changed**. On quiet days nothing is posted. If the daily data is missing, it creates an **Asana task** instead of staying silent.

Published as an **anonymised** reference implementation: all IDs, names and credentials are placeholders. Node names and code comments are in **German**; a [glossary](#glossary-german--english) is at the end.

---

## What the workflow does

```mermaid
flowchart LR
    T1[Täglich 7:30 Uhr<br/>daily 07:30] --> S[Einstellungen<br/>settings]
    T2[Von Hand starten<br/>manual] --> S
    S --> B[Meldungen lesen<br/>BigQuery]
    B --> O[Meldungen ordnen<br/>group per account]
    O --> W{Slack oder Asana}
    W -- slack --> P[Slack-Post]
    W -- asana --> A[Asana-Aufgabe an Admin]
```

| Lane | Nodes | Details |
|---|---|---|
| 1 · Start | `Täglich 7:30 Uhr`, `Von Hand starten`, `Einstellungen` | Runs daily (also on weekends) or by hand. All settings live in one Code node. |
| 2 · Read | `Meldungen lesen (BigQuery)` | `SELECT * FROM <view>`: one row per message of the day (see [Input](#input-the-bigquery-view)). *Always Output Data* is on, so an empty result still reaches the next node. Retries 3×. |
| 3 · Sort | `Meldungen ordnen` | Groups the rows per account and builds one Slack text per account. Missing daily data, or an account without a configured channel, becomes an Asana task. No rows → no output → nothing else runs. |
| 4 · Report | `Slack oder Asana`, `Slack-Post`, `Asana-Aufgabe an Admin` | Switch on `typ`. Slack posts to the account's channel (in test mode to one test user as a direct message). |

Example post (made-up values; in test mode the first line starts with `[TEST] `, mentions follow in a last line):

```
:red_circle: *Account Health Account A*, Stand 19.12.2026
• Kontostatus: AT_RISK (vorher NORMAL)
• Verspätete Versendung: BAD (5,2 %, Ziel < 4,0 %)
Bitte in Seller Central unter „Kontozustand“ prüfen.
```

## Input: the BigQuery view

The workflow does not call Amazon itself. It expects a BigQuery view that compares today's account health report with the previous day and returns **only the messages of the day**. The data behind it is Amazon's SP-API report `GET_V2_SELLER_PERFORMANCE_REPORT` (one JSON document per account and day), fetched by a separate daily job.

Columns the workflow uses:

| Column | Meaning |
|---|---|
| `datum` | reference day (`YYYY-MM-DD`) |
| `konto` | account key, must match the keys in `Einstellungen` (e.g. `ACCOUNT_A`) |
| `anzeige` | account name shown in the post |
| `art` | `alarm`, `entwarnung` (all clear) or `frische` (daily data missing) |
| `text` | ready-made German line for the post, e.g. `Kontostatus: AT_RISK (vorher NORMAL)` |
| `regel`, `kennzahl` | rule and metric; only used to sort the lines (`ORDER BY konto, regel, kennzahl`) |

Rules the view implements in the reference setup (only **changes** against the previous day are reported):

| Rule | Field in the report | Alarm when |
|---|---|---|
| A1 | `accountStatuses[].status` | not `NORMAL`, and new or different from the previous day |
| A2 | `accountHealthRating.ahrStatus` | not `GREAT`/`GOOD`, and new or different |
| A3 | `status` of a performance metric (order defect rate FBA/FBM, late shipment, cancellation, valid tracking, on-time delivery, invoice defects) | switches to `BAD` |
| A4 | `defectsCount` of a policy metric, `policyViolationWarnings.warningsCount` | counter **rises** (the existing backlog is not reported every day) |
| all clear | A1–A3 | the value is back to normal |
| F0 | – | no report for an account on the reference day |

Further columns (`name`, `status`, `status_vortag`, `wert`, `ziel`, `anzahl`, …) may be returned for debugging; the workflow ignores them.

## Setup

1. **Import** `workflow/account_health_check.json` into n8n. Keep it unpublished until the test alert worked.
2. **Credentials** (select them in the three nodes after the import):
   - *Google Service Account API* for BigQuery. Recommended: a service account with the project role *BigQuery Job User* and read access to the view's dataset only; authorise the view on the raw dataset so the account never sees the raw data.
   - *Slack API* (bot token with `chat:write`; invite the bot to every target channel).
   - *Asana OAuth2*.
3. **BigQuery node:** set your project ID and view in the query.
4. **Asana node:** workspace, project and assignee GIDs.
5. **Workflow settings:** check them after the import (the timezone in the file is `Europe/Berlin`) and, optionally, choose an error workflow.
6. **`Einstellungen` node:**

```js
test: true,                 // true → every post goes to testKanal instead of the account channels
testKanal: 'U00000000',     // Slack user ID (bot sends a DM) or channel ID for test messages
kanaele: { ACCOUNT_A: 'C00000001', … },   // channel per account; empty → Asana task instead
erwaehnungen: { ACCOUNT_A: ['U00000002'] }, // users to mention per account
entwarnung: true,           // post an all-clear when an alarm is resolved
```

## Testing

1. Run it by hand: on a normal day nothing is posted (the view returns no rows).
2. Pin two fabricated rows on the BigQuery node (*Edit Output*), e.g.
   `[{"datum":"2026-12-19","konto":"ACCOUNT_A","anzeige":"Account A","art":"alarm","text":"Kontostatus: AT_RISK (vorher NORMAL)"}]`,
   run again with `test: true` and check the direct message. **Unpin afterwards.**
3. Enter the channels, set `test: false`, send one test alert to the real channel, then publish.

## Placeholders

| Placeholder | Replace with |
|---|---|
| `your-gcp-project` | your Google Cloud project ID |
| `account_health.account_health_daily` | dataset and name of your alert view |
| `YOUR_BIGQUERY_CREDENTIAL_ID`, `YOUR_SLACK_CREDENTIAL_ID`, `YOUR_ASANA_CREDENTIAL_ID` | your n8n credentials (or select them in the nodes) |
| `YOUR_ASANA_WORKSPACE_GID`, `YOUR_ASANA_PROJECT_GID`, `YOUR_ASANA_USER_GID` | Asana workspace, project and assignee |
| `ACCOUNT_A`, `ACCOUNT_B`, `ACCOUNT_C` | your account keys (same as in the view) |
| `U00000000` | Slack user (or channel) ID for test messages |
| `C00000001`, `U00000002` | examples for a channel ID and a user to mention |

## Glossary (German → English)

| German | English |
|---|---|
| Einstellungen | settings |
| Meldungen lesen / ordnen | read / sort messages |
| Täglich 7:30 Uhr / Von Hand starten | daily 07:30 / start manually |
| Konto, Kontostatus | account, account status |
| Kontozustand | account health |
| Alarm / Entwarnung | alarm / all clear |
| Frische, Tagesstand fehlt | freshness, daily data missing |
| Kanal, Erwähnungen | channel, mentions |
| Stand | as of |
| vorher | previously |
| Verspätete Versendung | late shipment |
| Bestellmängelquote | order defect rate |
| Fälle in 180 Tagen | cases in 180 days |
| Bitte in Seller Central unter „Kontozustand“ prüfen | please check *Account Health* in Seller Central |
| Aufgabe | task |
