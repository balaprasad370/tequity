# Two-way sync: Tequity portal and Salesforce

Status: draft v4. Audience: the engineer building this. The source brief is `Round1-Problem Statement.html`.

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
| A12 | Is there a daily API limit besides 100/s? | None that a 216,000-call drain would hit. | The drain stalls until the allowance resets; we would need batch APIs. |
| A13 | What is already in place? | Existing records are loaded and matched on both sides; login, permissions, credential storage, log masking and data retention are handled. | Each becomes extra work before go-live. |
| A14 | How is traffic spread over a day? | 2 h at 20/s, 8 h at 5/s, 14 h at 1/s (section 2.1). | Recompute capacity and storage. |
| A15 | How long does applying one webhook take? | 20 ms of database time. Not measured. | At 200 ms the pool handles only 50/s and we need the queue. |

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
| `GET /records/{id}` | Portal user | Current values plus last edit (`updated_by`, `updated_at`). |
| `GET /records/{id}/history` | Portal user | Versions newest first by `changed_at`, paged: who, when, source, field, old, new, applied. |
| Salesforce record API | Sync worker | Create (upsert) and update. Query by last-modified for catch-up (A3). |

**One codebase, two processes.** The API service and the sync worker deploy separately, so a slow or dead Salesforce never blocks users or webhooks. The only thing that crosses between them is **rows in Postgres** (the outbox).

**The outbox is a table in the same Postgres, not a separate database.** The edit and the "send this to Salesforce" row must commit in one transaction. With two databases, a crash between the two writes loses the call or sends a change that never happened.

### 2.1 Traffic, capacity and the queue decision

All inputs here are assumptions (A1, A14, A15). Measure them before relying on the result.

**Daily edits**

```text
2 h  x 3,600 x 20/s   = 144,000
8 h  x 3,600 x  5/s   = 144,000
14 h x 3,600 x  1/s   =  50,400
total                 = 338,400 edits/day   (ceiling at 20/s all day: 1,728,000)
```

**Peak load on our side**

| Source | Rate |
|---|---|
| Webhooks from sales edits | 10/s |
| Webhooks echoing our own writes | up to 10/s |
| Portal saves | 10/s |
| Worker sends | 10/s normally, 80/s while draining |

Echoes double the inbound webhooks: **20/s**, not 10/s.

**Capacity**

```text
one API instance, 10 database connections, 20 ms each = 10 / 0.020 = 500 webhooks/s
peak need                                             = 20/s      = 4% of that
bulk edit burst, assumed 200/s                        = 40% of that
```

**Servers to start with:** 2 API instances (for availability), 1 active worker and 1 standby, 1 Postgres primary with a standby (assume 4 vCPU, 16 GB). Keep total connections under the database limit.

**Storage:** at an assumed 2 KB per change including indexes, 338,400 x 2 KB = about 0.7 GB/day, 250 GB/year.

**Decision: no queue in version 1.** The webhook updates the database directly. Peak load is far below capacity, and a direct write means `200` really means applied.

**Add a queue when any of these is true in a load test or production:**

- inbound webhooks stay above 250/s (half of one instance's capacity);
- webhook response time p99 is above 2 s, or requests wait for a database connection;
- Salesforce times out or retries because we answer too slowly;
- we must accept webhooks while the database is down.

**What changes then**

```mermaid
flowchart LR
  SF[(Salesforce)] --> EP[Webhook endpoint: verify, enqueue, 200]
  EP --> Q[[Queue]]
  Q --> C[Consumers]
  C --> DB[(Postgres)]
```

| Topic | Rule |
|---|---|
| Which queue | First choice: `webhook_inbox` as the queue (add `status`, `attempts`; consumers claim with `SKIP LOCKED`). No new system. Use a broker only if we must accept webhooks while Postgres is down. |
| Acknowledge | `200` only after the event is durably stored. It now means "received", not "applied". |
| Consumers | Same transaction as section 5. Mark the event processed in that transaction. |
| Order | Not required: section 7 orders by edit time, so consumers can run in parallel. |
| Duplicates | Still dropped by `event_id`. |
| Failures | Backoff as in 10.2; after 10 attempts move to dead and alert. |
| Watch | Age of the oldest unprocessed event: alert above 30 s. |

Portal saves stay direct in both versions, because the user needs the result at once. Outbound calls already go through a queue: the outbox.

## 3. Subproblems, in build order

| Order | Subproblem | Why here |
|---|---|---|
| 1 | Decide the current value of each field and keep history | Riskiest. Every other part depends on this rule, and a mistake loses data. |
| 2 | Accept webhooks safely (signature, duplicate, order) | First path that feeds the rule. |
| 3 | Never lose an outbound call (outbox + worker) | Survives crashes and restarts. |
| 4 | Stop loops | Both directions exist now, so loops become possible. |
| 5 | Retries, backoff, rate limit, circuit breaker | Hardens the outbound path. |
| 6 | Catch up on missed Salesforce edits | Needs 1 to 5. |
| 7 | Metrics and alerts | Watches the finished system. |

## 4. Data we store

```mermaid
erDiagram
  CUSTOMER ||--o{ CONTACT : has
  CUSTOMER ||--o{ FIELD_STATE : "per field"
  CONTACT  ||--o{ FIELD_STATE : "per field"
  CUSTOMER ||--o{ RECORD_VERSION : "versions"
  CONTACT  ||--o{ RECORD_VERSION : "versions"
  RECORD_VERSION ||--|{ FIELD_HISTORY : contains
  CUSTOMER ||--o{ OUTBOX : "pending push"
  CONTACT  ||--o{ OUTBOX : "pending push"
```

| Table | Key columns | Purpose |
|---|---|---|
| `customer` | `id` uuid PK, `sf_id` unique null, `name`, `status`, `owner`, `version`, `created_at`, `created_by`, `updated_at`, `updated_by` | Current values and last edit. |
| `contact` | `id` uuid PK, `sf_id` unique null, `customer_id` FK, `full_name`, `phone`, `email`, `city`, `owner`, `version`, `created_at`, `created_by`, `updated_at`, `updated_by` | Current values and last edit. |
| `field_state` | PK (`record_id`, `field`); `changed_at`, `changed_by`, `source`, `event_id`, `record_version`, `sf_value`, `sf_seen_at` | Why the current value won, and what we believe Salesforce holds. |
| `record_version` | `id` PK, `record_id`, `version_no`, `source`, `changed_by`, `changed_at`, `received_at`, `event_id` null; unique (`record_id`, `version_no`) | One row per change: who, when, from where. Append only. |
| `field_history` | `id`, `version_id` FK, `field`, `previous_value`, `new_value`, `changed_at`, `applied` | What that change did to each field. Append only. Losing edits are stored too (`applied = false`). |
| `webhook_inbox` | `event_id` PK, `payload`, `received_at`, `result` | Duplicate detection and audit. |
| `outbox` | `id`, `record_id`, `fields[]`, `status`, `attempts`, `next_attempt_at`, `locked_until`, `last_error`, `created_at`, `sent_at` | Pending and sent calls to Salesforce. |
| `send_lease` | `record_id` PK, `token`, `locked_until` | At most one call in flight per record. |
| `sync_state` | `key`, `value` | Circuit breaker state, catch-up watermark and cursor. |

- `source` is `salesforce`, `portal` or `reconcile`. `status` is `pending`, `in_flight`, `done` or `dead`.
- `record_id` is our uuid. `field_state`, `record_version` and `outbox` point at either record table, so they also carry `object_type`.
- Our uuid exists before Salesforce knows the record; `sf_id` is filled in later.
- A contact can arrive before its customer. Create a placeholder customer holding only `sf_id`, and fill it when its event arrives. For this reason non-key columns are nullable.
- `outbox` stores **which fields** to send, not the values. The worker reads current values at send time, so a retry never sends a stale value.
- Index `outbox (status, next_attempt_at)` and `record_version (record_id, changed_at)` and `field_history (version_id)`.

### 4.1 Version history

Every accepted change creates **one version** of the record, written in the same transaction as the change.

| version_no | changed_at | changed_by | source | field | previous | new | applied |
|---|---|---|---|---|---|---|---|
| 1 | 10:00 | sales.user | salesforce | phone | (none) | A | yes |
| 2 | 11:00 | finance.user | portal | city | (none) | Noida | yes |
| 3 | 11:05 | sales.user | salesforce | phone | A | B | yes |
| 4 | 10:30 (arrived late) | sales.user | salesforce | phone | B | C | no |

- `version_no` counts up in the order **we recorded** changes, assigned while the record is locked. It never changes.
- `changed_at` is when the edit **happened**. Show timelines ordered by `changed_at`.
- `previous_value` is the current value at the moment we recorded the change. For a late edit it is not what that user saw.
- **Last edit** of a contact is `updated_at` / `updated_by`: the newest `changed_at` among applied changes. A late older change never moves it backwards.
- **Who added it:** `created_by` / `created_at` come from the earliest change we know. If an earlier one arrives late, they move back to it.
- These make a version: a webhook create, a portal create, a webhook or portal update, and a catch-up change (`source = reconcile`, actor and time approximate).
- Do not create versions: duplicates, echoes, our own pushes and retries, rejected (`409`) saves.
- History is never updated or deleted. The application's database role gets only `INSERT` and `SELECT` on both history tables.
- Value of a field at time T: the history row for that field with the highest ordering key (section 7.2) up to T.

## 5. Inbound: webhook to database

1. Verify `X-Signature` = HMAC-SHA256(secret, `X-Timestamp` + "." + raw body) with a constant-time compare. Reject timestamps older than 5 minutes. Accept two secrets during rotation.
2. Validate the payload. Unknown fields are ignored and logged. An invalid payload gets `400` and an alert.
3. Open **one transaction**:
   1. `INSERT INTO webhook_inbox ... ON CONFLICT (event_id) DO NOTHING`. No row inserted means duplicate: stop, return `200`.
   2. Find the record by `sf_id` (create it if new) and lock it with `SELECT ... FOR UPDATE`.
   3. Apply the rule in section 7 to each changed field and write history.
   4. If a field now differs from `sf_value`, add an outbox row (section 7, repair).
4. Commit, then return `200`.

If the database fails, the transaction rolls back (inbox row included) and we return `5xx`, so a retry is processed normally. At a peak of 20 events/s, doing this inside the request is enough; section 2.1 says when to add a queue.

## 6. Outbound: portal edit to Salesforce

**Save (API service), one transaction:** lock the record; check for a clash (section 7); update the record, `field_state`, `record_version` and `field_history`; insert an `outbox` row. If any step fails, nothing is saved and the user sees an error.

**Send (sync worker):**

1. Every second, pick records whose pending rows are **all** due (`next_attempt_at <= now()`), oldest first.
2. Take the record's lease and mark its pending rows `in_flight` (section 7.1). Merge them into one call.
3. Read current values. Send only fields where current value differs from `sf_value`. If none differ, mark `done` without calling.
4. A contact waits until its customer has an `sf_id`.
5. Commit the claim, then call with a 10 s timeout. No database transaction stays open during the call. Creates use upsert on `Portal_Id__c` (A9).
6. On success, in one transaction with the record locked: set `sf_value` to what was sent and `sf_seen_at = now()`, save `sf_id`, mark `done`. If the value changed while the call was in flight, add a new outbox row. Release the lease.

Delivery is **at least once**. Repeating an update with the same values is harmless, and upsert makes a repeated create harmless.

## 7. Which edit is current

**Rule: last writer wins, per field**, ordered by `changed_at` (the edit time), **never by arrival time**.

- Webhook: `changed_at` = `occurredAt`.
- Portal save: `changed_at` = our server time (A4).
- Exact tie across sides: Salesforce wins. Tie within one side: the higher `event_id` wins. Both choices are arbitrary but always the same. `reconcile` ranks as Salesforce. Portal saves cannot tie each other (7.2).

```text
for each field in the incoming change:
    wins = (changed_at, source_rank, event_id) > (state.changed_at, state.source_rank, state.event_id)
    write field_history(applied = wins)           # always, under this change's record_version
    if wins: update current value and field_state
    if source is salesforce and changed_at > state.sf_seen_at:
        state.sf_value, state.sf_seen_at = value, changed_at
```

Because only the changed fields are touched, edits to different fields both survive. Row locking makes two simultaneous writes to one record run one after the other.

**Two portal users, same field (A10).** The form sends the `version` it loaded. If a field being saved has `record_version` greater than that, return `409` with the current value and who set it. Changes to other fields do not clash.

**Repair rule (keeps both sides equal).** After applying a human Salesforce edit, if `current value != sf_value`, add an outbox row. Example: finance edits city at 10:00, sales edits it at 10:01, our push lands at 10:02, and the 10:01 webhook arrives at 10:03. The sales value wins here (newer), but Salesforce now holds the older finance value, so we push the winner back.

### 7.1 Concurrency

**Rule:** every write to a record, from any path, locks that record's row first. No lock is held across a network call.

| Race | Protection |
|---|---|
| Webhook and portal save on one record | `SELECT ... FOR NO KEY UPDATE` on the record, then read `field_state`. The second waits and sees the first's result. `READ COMMITTED` is enough. |
| Same `eventId` delivered twice at once | The inbox primary key makes the second insert wait. It does nothing if the first commits, and proceeds if the first rolls back. |
| Two events create the same record | `INSERT ... ON CONFLICT (sf_id) DO NOTHING`, then select with the lock. Same for placeholder customers. |
| Two portal users, same field | `baseVersion` check made **after** the lock is held; the second gets `409`. |
| Two workers pick the same record | `send_lease` primary key on `record_id`. |
| Newer edit while a call is in flight | It gets its own outbox row, which waits for the lease. Success handling compares current value with the sent value. |
| Webhook lands while a call is in flight | Applied normally. After the call, current differs from what we sent, so the current value is sent again. |
| Worker stalls and its lease expires | Each lease has a random `token`. Only the holder of the current token may record a result. |
| Catch-up and sender on one record | Catch-up skips leased records and does not move the watermark past a skipped one. |

**Claiming a record:**

```sql
INSERT INTO send_lease (record_id, token, locked_until)
VALUES ($1, $2, now() + interval '60 seconds')
ON CONFLICT (record_id) DO UPDATE
  SET token = EXCLUDED.token, locked_until = EXCLUDED.locked_until
  WHERE send_lease.locked_until < now()
RETURNING token;  -- no row: someone else holds it
```

Release deletes the row `WHERE record_id = $1 AND token = $2`. When taking over an expired lease, claim that record's `in_flight` rows too.

**One active worker.** The worker holds a Postgres advisory lock; a standby waits for it. If the worker loses that database connection, it stops sending at once. A new leader waits 15 s (longer than the call timeout) before its first call.

**Parallel sends.** Up to 40 calls in flight (80 calls/s x 0.5 s assumed latency). Claim only as many records as there are free slots, so leases do not expire while waiting.

**Database safety.** `lock_timeout` 3 s, `statement_timeout` 5 s. Retry a transaction up to 3 times on deadlock or serialization errors. A transaction updates one record; a parent placeholder is inserted before the child is locked.

**Ambiguous timeout.** A timed-out call may still be applied by Salesforce, possibly after a newer one. Catch-up detects this: if the last modifier is our integration user and the value is one we sent earlier, it is not a sales edit. Record it as `sf_value` and send the current value again.

### 7.2 Timestamp rules (`occurredAt`)

The latest edit time decides what is shown, so timestamps must be handled strictly.

| Case | Rule |
|---|---|
| Format | ISO 8601 with a time zone. Store as `timestamptz` in UTC, millisecond precision. Never compare as text or local time. |
| Missing or unreadable | `400`, alert. Never substitute the arrival time. |
| Webhook arrives late | Compare its `occurredAt`. If older, it goes to history only. |
| `occurredAt` ahead of our receive time by up to 5 s | Normal clock drift; use as is. |
| Ahead by more than 5 s | Use our receive time for ordering, keep the original in the inbox payload, alert. A bad clock must not block a field for hours. |
| Very old `occurredAt` (after an outage) | Accept. Age alone is never a reason to reject. (The 5-minute signature check uses the send time `X-Timestamp`, not `occurredAt`.) |
| Portal save time | Database `clock_timestamp()` taken **after** the row lock. `now()` is the transaction start, so a save that waited for the lock would look older. |
| Portal save over a value with a later time | The user saw that value and replaced it, so set `changed_at = max(clock_timestamp(), state.changed_at + 1 ms)` per field. Otherwise a Salesforce clock slightly ahead would make the newer save lose. |

For a portal save the clamp in the last row is per field: each `field_state` and its history use that field's time, and `record_version.changed_at` is the latest of them.

**Check to keep true:** for every field, the current value equals the history row with the highest `(changed_at, source_rank, event_id)`. Test this with webhooks delivered in random order: every order must end in the same values.

## 8. Duplicates and out-of-order webhooks

**Duplicate:** same `eventId` hits the inbox primary key. Return `200`, change nothing.

**Older event after a newer one:** compare per field. The older value loses and goes to history with `applied = false`. If it changes a field the newer event did not touch, that field is applied.

| Arrival | `occurredAt` | Change | Result |
|---|---|---|---|
| 1st | 11:05 | phone = B | phone = B |
| 2nd | 11:00 | phone = A, city = Pune | phone stays B (A kept in history), city = Pune |

**If a webhook carries the full record (A2):** a field counts as changed only if it differs from `sf_value` **and** the event is newer than `sf_seen_at`. Otherwise an unchanged old value could overwrite a newer portal edit. This diff cannot see a field that changed and changed back between two events.

## 9. Stopping loops

1. **Only a difference creates a call.** The worker never sends a value that equals `sf_value`.
2. **Echoes are recognised.** When `changedBy` is our integration user (A6), the webhook only updates `sf_value` / `sf_seen_at`. It never changes current values and **never creates an outbox row**.
3. **Human webhooks create at most one repair call each**, and duplicates are already dropped.

Rule 2 also covers Salesforce reformatting a value (for example a phone number): the echo differs from our value, but cannot trigger another push. Log these mismatches.

An echo never creates a record. (Catch-up may queue a repair for our own late write, see 7.1; that comes from a query, not from a webhook.) A new record's echo is matched by `Portal_Id__c`, which we add to the webhook payload as `externalId`. If it cannot be matched, it is ignored.

## 10. Failures and the 6-hour outage

### 10.1 Which failures to retry

| Failure | Action | Counts toward `dead` | Counts toward breaker |
|---|---|---|---|
| Timeout, connection error, `5xx` | Retry with backoff | Yes, only while breaker is closed | Yes |
| `429` or request-limit error (Salesforce may use `403`) | Pause all sends, slow down | No | No |
| Record lock error (`UNABLE_TO_LOCK_ROW`, may arrive as `400`) | Retry with backoff | Yes | No |
| `401` | Refresh token, retry once; if still failing, pause all sends and alert | No | No |
| Other `4xx` (bad data, record not found) | Mark `dead`, store the error, alert | At once | No |
| Database down or transaction fails | Roll back. Portal user sees an error; webhook gets `5xx` | n/a | No |
| Worker crashes mid-call | Lease expires, record is claimed again | No | No |

Check the exact error codes against the client's Salesforce documentation.

### 10.2 Backoff

Exponential backoff with **full jitter**, so failed rows do not all return at the same moment:

```text
delay = random(0, min(300 s, 1 s x 2^(attempt - 1)))
ceilings: 1, 2, 4, 8, 16, 32, 64, 128, 256, 300 s
```

- `attempts` and `next_attempt_at` are stored in the outbox, so a restart keeps the schedule.
- After **10 counted attempts** the rows become `dead`. A person can requeue them.
- A record in backoff blocks only itself. A newer edit to it waits and is merged into the same retry.
- Retries use at most 20% of the send rate while new rows are waiting.
- Database transaction retries are separate: 3 tries, 50 to 500 ms apart.

### 10.3 Rate limit

One token bucket in the worker: refill **80/s**, capacity **20**, so no one-second window exceeds 100. Sends, retries, probes and catch-up queries all use it. It starts empty after a restart.

On `429`: wait for `Retry-After` (5 s if absent), halve the rate, then add 5/s every 10 s without another `429`, up to 80/s.

### 10.4 Circuit breaker

```mermaid
stateDiagram-v2
  [*] --> Closed
  Closed --> Open: failures cross threshold
  Open --> CatchUp: 3 probes in a row succeed
  CatchUp --> Open: query fails
  CatchUp --> Ramp: missed edits applied
  Ramp --> Open: error rate 10% or more
  Ramp --> Closed: stable at full rate
```

| State | Sends | What happens |
|---|---|---|
| `closed` | Yes, up to 80/s | Normal. |
| `open` | No | Rows stay `pending`; attempts are not counted. Probe every 30 s (with jitter). |
| `catch_up` | No | Pull the edits missed from Salesforce (10.6). |
| `ramp` | Yes, 10, 20, then 40/s, 30 s each | Then 80/s and `closed`. |

- **Opens when:** 10 consecutive counted failures, **or** at least 50% of calls fail over 30 s with at least 20 calls. The second catches a half-working Salesforce.
- **Quiet hours:** if there has been no call for 60 s, send a heartbeat read. 3 failed heartbeats also open the breaker.
- **Detecting recovery:** automatic, no manual step. The probe is a cheap authenticated read. After one success, probe twice more, 10 s apart; any failure restarts the count. This stops flapping.
- **A read can succeed while writes fail.** `ramp` covers that: it reopens if writes fail.
- A webhook arriving while `open` triggers a probe early (at most one every 10 s).
- **State is saved in `sync_state`.** A restart during an outage stays `open`; a restart in `catch_up` resumes from the saved cursor; a restart in `ramp` begins again at 10/s.
- Rows that failed just before the breaker opened get `next_attempt_at = now()` when it recovers.

### 10.5 During the outage

Portal users keep working. Every edit is committed with its outbox row in Postgres, so it survives restarts. Nothing is held only in memory.

### 10.6 Recovery, in this order

1. **Detect.** The probe succeeds 3 times and the breaker enters `catch_up`.
2. **Catch up first.** Query Salesforce for records modified since the watermark minus 5 minutes. The watermark is the start time of the last successful catch-up, so it covers the whole outage. For each field whose value differs from `sf_value`, apply it through the section 7 rule with `source = reconcile` (except our own late writes, 7.1). Save the cursor after each page.
3. **Then drain** the outbox, oldest first, through `ramp`. Fields that Salesforce won in step 2 now match `sf_value` and are skipped.

Draining first would overwrite newer sales edits whose webhooks we never received. The same catch-up also runs every 15 minutes while `closed`, to repair silently lost webhooks.

**Limit of catch-up:** it sees only the latest value and the record's last-modified time and user, not each field's. Intermediate edits are missing from our history, and a field may be judged newer than it was. If Salesforce field history is available, use it (open question).

### Arithmetic

Worst case: portal stays at peak (10 edits/s) for all 6 hours, with no merging of edits.

```text
backlog            = 10 edits/s x 21,600 s             = 216,000 calls

ramp (10 new edits/s keep arriving)
  30 s at 10/s     removes (10 - 10) x 30              = 0
  30 s at 20/s     removes (20 - 10) x 30              = 300
  30 s at 40/s     removes (40 - 10) x 30              = 900
full rate          (216,000 - 1,200) / (80 - 10)       = 3,069 s
drain time         = 90 + 3,069                        = 3,159 s  = 52.6 min

if no new edits    = 90 + (216,000 - 2,100) / 80       = 2,764 s  = 46.1 min

detection          = up to about 30 s + 2 x 10 s       = about 50 s
catch-up queries   = 216,000 changed records / 2,000   = 108 calls
```

Merging edits per record only shortens the drain. The 108 query calls are small against the rate limit; applying 216,000 changed records takes about 216,000 / 500 = 432 s = 7.2 min with 10 parallel transactions (A15), longer while sharing the database with live traffic. With detection (0.8 min) and the drain (52.6 min), full recovery is about 61 minutes. Without a query API (A3), reading all records one by one takes 5,000,000 / 80 = 62,500 s = 17.4 hours.

The 30-second target does not apply during catch-up. New edits wait behind the backlog (oldest first).

## 11. Three numbers to watch

| Metric | Call someone when |
|---|---|
| Age of the oldest `pending` outbox row | over 5 min while the breaker is closed, or breaker open over 15 min |
| Webhook lag (`commit time - occurredAt`), p99 | over 30 s for 5 min |
| Count of `dead` outbox rows | above 0 |

## 12. Left out of this version

Deletes and merges, Salesforce login screens, portal UI, a second region, load tests against real Salesforce, batch/composite APIs, multiple active workers, history pruning, a periodic full drift check, the initial data load, and security beyond webhook signatures (see A13).

## 13. How to build it

Stack: TypeScript on Node.js 20+, Postgres. Salesforce is replaced by a **fake CRM** we write, which can be told to duplicate, reorder, return `429`/`5xx`, or go down. Code is optional in the brief, but follow this order if you build it.

Suggested layout:

```text
src/api/         webhook and portal endpoints
src/worker/      sender, rate limiter, breaker, catch-up
src/core/        merge rule (pure functions, no I/O)
src/db/          migrations and queries
src/fake-crm/    fake Salesforce
test/
```

Finish each step, pass its checks, then commit. One step is at least one commit; the message says what you decided.

| Step | Build | Done when | Commit message |
|---|---|---|---|
| 1 | Migrations for section 4, including history permissions | Fresh database migrates with one command | `Add schema for records, versions, history, inbox, outbox` |
| 2 | Merge rule (section 7) | Unit tests: random arrival order gives the same result; future and late timestamps follow 7.2; newer wins, older is kept in history, different fields both survive, tie goes to Salesforce | `Add per-field last-writer-wins merge` |
| 3 | Webhook endpoint (section 5) | Bad signature is `401`; duplicate changes nothing; older event cannot overwrite; contact before customer works; concurrent copies of one event apply once | `Accept signed webhooks idempotently` |
| 4 | Portal save (section 6) | Record, version and outbox row commit or roll back together; history endpoint shows who changed what and when; of two simultaneous same-field saves, one gets `409` | `Save portal edits with a transactional outbox` |
| 5 | Sync worker (section 6) | Create gets an `sf_id`; a retried create makes one record; two workers never send one record at once; an edit during a call is sent afterwards | `Send outbox rows to Salesforce` |
| 6 | Loop and repair rules (sections 7, 9) | Echo creates no outbox row; late sales edit is pushed back once | `Suppress echoes and repair overwritten values` |
| 7 | Retries, backoff, limiter, breaker (10.1 to 10.4) | Calls never exceed the configured cap; fake CRM down opens the breaker and no row goes `dead`; bringing it up closes the breaker with no manual step; restart keeps rows and breaker state | `Handle failures, rate limit and outages` |
| 8 | Catch-up (10.6) | A sales edit made during an outage with no webhook survives the drain | `Reconcile missed edits before draining` |
| 9 | Metrics (section 11) and a one-command demo | `npm install` then `npm run demo` shows duplicate, out-of-order, loop and outage; a load test measures webhook time and confirms 200/s | `Add metrics and demo` |
