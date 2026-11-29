# Two-way sync: Tequity portal and Salesforce

Status: draft v1. Audience: the engineer building this. The source brief is `Round1-Problem Statement.html`.

## The problem

A client's sales team works in Salesforce. Finance and customer-success staff work in the Tequity portal (Postgres). Both hold the same customers and contacts, and both can create and update them.

We must keep the two copies in sync:

- A change on either side shows on the other within **30 seconds** while both systems are up.
- Edits to **different fields** of one record both survive. Edits to the **same field** leave one current value, and every earlier value stays in history with who and when.
- Webhooks can be **duplicated** or arrive **out of order**.
- Our own update must **not loop** back and forth.
- Salesforce can be **down for 6 hours**. Webhooks from that window may never arrive. Our pending calls must survive a restart.
- We may call Salesforce at most **100 requests/second**, retries included.
- 5 million records. We build only our side; Salesforce stays as it is.

Fields in scope: customer `name`, `status`, `owner`; contact `full_name`, `phone`, `email`, `city`, `owner`, and its `customer`.

## 1. Assumptions and open questions

| # | Question | Assumption we build on | If the answer is the other way |
|---|---|---|---|
| A1 | Peak and quiet edit rate? | Peak 20 edits/s (10 from each side), quiet 1/s. | Above 80 portal edits/s the queue grows and 30 s fails; we would need batch APIs. |
| A2 | Changed fields only, or full record? | Changed fields only. | Full snapshots are diffed first (section 8). |
| A3 | Can we ask Salesforce what changed during an outage? | Yes: query records by last-modified time, up to 2,000 per call. | Edits whose webhooks were lost stay lost until that record is edited again. |
| A4 | What orders a portal edit (the sample has no time)? | Our server's clock at save. The actor comes from the login session, not the request body. | A client-supplied time could be wrong or forged; we would still not trust it. |
| A5 | Are the two clocks close enough to compare? | Yes, both NTP-synced, within about 1 s. | Near-simultaneous cross-side edits can pick the wrong winner; we would need a version from Salesforce. |
| A6 | Can we tell our own writes apart in a webhook? | Yes: we write as a dedicated integration user, shown in `changedBy`. | We would compare values only, which is weaker (section 9). |
| A7 | How are webhooks authenticated? | HMAC-SHA256 over timestamp + raw body, shared secret. | Use what Salesforce can send (for example mTLS or an IP allow-list). |
| A8 | Does Salesforce retry a failed webhook? | It retries for a while, with no guarantee. | With no retries, the catch-up query must run far more often. |
| A9 | How is a create made safe to retry? | A unique external-ID field `Portal_Id__c` in Salesforce, used to upsert. | This touches Salesforce config. Without it, search before retrying a timed-out create. |
| A10 | What does the second portal user see on a same-field clash? | Their save is rejected and the newer value shown. Only accepted values go to Salesforce. | Silent last-write-wins: simpler, but the user never learns they overwrote someone. |
| A11 | How do `owner` users map between systems? | A static mapping table. | An unmapped owner blocks that record's sync; we would need user sync. |

## 2. Systems and boundaries

```mermaid
flowchart LR
  SU[Sales user] --> SF[(Salesforce)]
  PU[Finance / CS user] --> API
  SF -- "A: webhook (HTTPS + HMAC)" --> API[Portal API service]
  API --> DB[(Postgres)]
  W[Sync worker] --> DB
  W -- "B: record API (HTTPS, max 100/s)" --> SF
```

| Interface | Caller | Contract |
|---|---|---|
| `POST /webhooks/salesforce` | Salesforce | Signed JSON event. `200` = stored (or already seen). `401` bad signature. `400` bad payload. `5xx` = please retry. |
| `PATCH /records/{id}` and `POST /records` | Portal user | Changed fields only, plus `baseVersion`. `409` on a same-field clash. |
| Salesforce record API | Sync worker | Create (upsert) and update. Query by last-modified for catch-up (A3). |

**One codebase, two processes.** The API service and the sync worker deploy separately, so a slow or dead Salesforce never blocks users or webhooks. The only thing that crosses between them is **rows in Postgres** (the outbox).

**The outbox is a table in the same Postgres, not a separate database.** The edit and the "send this to Salesforce" row must commit in one transaction. With two databases, a crash between the two writes loses the call or sends a change that never happened.

## 3. Subproblems, in build order

| Order | Subproblem | Why here |
|---|---|---|
| 1 | Decide the current value of each field and keep history | Riskiest. Every other part depends on this rule, and a mistake loses data. |
| 2 | Accept webhooks safely (signature, duplicate, order) | First path that feeds the rule. |
| 3 | Never lose an outbound call (outbox + worker) | Survives crashes and restarts. |
| 4 | Stop loops | Both directions exist now, so loops become possible. |
| 5 | Retries, rate limit, 6-hour outage | Hardens the outbound path. |
| 6 | Catch up on missed Salesforce edits | Needs 1 to 5. |
| 7 | Metrics and alerts | Watches the finished system. |
