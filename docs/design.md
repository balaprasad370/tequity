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

## 4. Data we store

```mermaid
erDiagram
  CUSTOMER ||--o{ CONTACT : has
  CUSTOMER ||--o{ FIELD_STATE : "per field"
  CONTACT  ||--o{ FIELD_STATE : "per field"
  CUSTOMER ||--o{ FIELD_HISTORY : logs
  CONTACT  ||--o{ FIELD_HISTORY : logs
  CUSTOMER ||--o{ OUTBOX : "pending push"
  CONTACT  ||--o{ OUTBOX : "pending push"
```

| Table | Key columns | Purpose |
|---|---|---|
| `customer` | `id` uuid PK, `sf_id` unique null, `name`, `status`, `owner`, `version` | Current values. |
| `contact` | `id` uuid PK, `sf_id` unique null, `customer_id` FK, `full_name`, `phone`, `email`, `city`, `owner`, `version` | Current values. |
| `field_state` | PK (`record_id`, `field`); `changed_at`, `changed_by`, `source`, `record_version`, `sf_value`, `sf_seen_at` | Why the current value won, and what we believe Salesforce holds. |
| `field_history` | `id`, `record_id`, `field`, `old_value`, `new_value`, `changed_by`, `changed_at`, `received_at`, `source`, `applied` | Append only. Losing edits are stored too (`applied = false`). |
| `webhook_inbox` | `event_id` PK, `payload`, `received_at`, `result` | Duplicate detection and audit. |
| `outbox` | `id`, `record_id`, `fields[]`, `status`, `attempts`, `next_attempt_at`, `locked_until`, `last_error`, `created_at`, `sent_at` | Pending and sent calls to Salesforce. |
| `sync_state` | `key`, `value` | Circuit breaker state and catch-up watermark. |

- `source` is `salesforce`, `portal` or `reconcile`. `status` is `pending`, `in_flight`, `done` or `dead`.
- `record_id` is our uuid. `field_state`, `field_history` and `outbox` point at either record table, so they also carry `object_type`.
- Our uuid exists before Salesforce knows the record; `sf_id` is filled in later.
- A contact can arrive before its customer. Create a placeholder customer holding only `sf_id`, and fill it when its event arrives. For this reason non-key columns are nullable.
- `outbox` stores **which fields** to send, not the values. The worker reads current values at send time, so a retry never sends a stale value.
- Index `outbox (status, next_attempt_at)` and `field_history (record_id, changed_at)`.

## 5. Inbound: webhook to database

1. Verify `X-Signature` = HMAC-SHA256(secret, `X-Timestamp` + "." + raw body) with a constant-time compare. Reject timestamps older than 5 minutes. Accept two secrets during rotation.
2. Validate the payload. Unknown fields are ignored and logged. An invalid payload gets `400` and an alert.
3. Open **one transaction**:
   1. `INSERT INTO webhook_inbox ... ON CONFLICT (event_id) DO NOTHING`. No row inserted means duplicate: stop, return `200`.
   2. Find the record by `sf_id` (create it if new) and lock it with `SELECT ... FOR UPDATE`.
   3. Apply the rule in section 7 to each changed field and write history.
   4. If a field now differs from `sf_value`, add an outbox row (section 7, repair).
4. Commit, then return `200`.

If the database fails, the transaction rolls back (inbox row included) and we return `5xx`, so a retry is processed normally. At 10 events/s, doing this inside the request is enough; no message queue is needed.

## 6. Outbound: portal edit to Salesforce

**Save (API service), one transaction:** lock the record; check for a clash (section 7); update the record, `field_state` and `field_history`; insert an `outbox` row. If any step fails, nothing is saved and the user sees an error.

**Send (sync worker):**

1. Every second, claim due rows with `FOR UPDATE SKIP LOCKED`, set `in_flight` and `locked_until = now() + 60s`. A crashed worker's rows become claimable again after the lease.
2. Only one call per record is in flight. Merge that record's pending rows into one call.
3. Read current values. Send only fields where current value differs from `sf_value`. If none differ, mark `done` without calling.
4. A contact waits until its customer has an `sf_id`.
5. Call with a 10 s timeout. Creates use upsert on `Portal_Id__c` (A9).
6. On success, in one transaction with the record locked: set `sf_value` to what was sent and `sf_seen_at = now()`, save `sf_id`, mark `done`. If the value changed while the call was in flight, add a new outbox row.

Delivery is **at least once**. Repeating an update with the same values is harmless, and upsert makes a repeated create harmless.
