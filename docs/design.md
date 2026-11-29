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
| `send_lease` | `record_id` PK, `token`, `locked_until` | At most one call in flight per record. |
| `sync_state` | `key`, `value` | Circuit breaker state, catch-up watermark and cursor. |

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

1. Every second, pick records whose pending rows are **all** due (`next_attempt_at <= now()`), oldest first.
2. Take the record's lease and mark its pending rows `in_flight` (section 7.1). Merge them into one call.
3. Read current values. Send only fields where current value differs from `sf_value`. If none differ, mark `done` without calling.
4. A contact waits until its customer has an `sf_id`.
5. Commit the claim, then call with a 10 s timeout. No database transaction stays open during the call. Creates use upsert on `Portal_Id__c` (A9).
6. On success, in one transaction with the record locked: set `sf_value` to what was sent and `sf_seen_at = now()`, save `sf_id`, mark `done`. If the value changed while the call was in flight, add a new outbox row. Release the lease.

Delivery is **at least once**. Repeating an update with the same values is harmless, and upsert makes a repeated create harmless.

## 7. Which edit is current

**Rule: last writer wins, per field**, ordered by `changed_at`.

- Webhook: `changed_at` = `occurredAt`.
- Portal save: `changed_at` = our server time (A4).
- Exact tie across sides: Salesforce wins. The choice is arbitrary but always the same.

```text
for each field in the incoming change:
    wins = (changed_at, source_rank) > (state.changed_at, state.source_rank)
    write field_history(applied = wins)           # always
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

### Error handling

| What fails | What we do |
|---|---|
| Database down or transaction fails | Roll back. Portal user sees an error; webhook gets `5xx`. Nothing is half-saved. |
| Salesforce timeout or `5xx` | Retry with backoff 1, 2, 4, 8 s ... capped at 5 min, with jitter. |
| `429` (slow down) | Pause all sends for `Retry-After`, then resume at half rate and ramp up. Does not count as a failed attempt. |
| `401` | Refresh the token. If still failing, pause sending and alert. |
| Other `4xx` (bad data) | Mark `dead`, record the error, alert. A person fixes and requeues. |
| Worker crashes mid-call | Lease expires, the row is retried (safe, see section 6). |

**Circuit breaker:** after 10 consecutive timeouts or `5xx`, stop sending and probe once every 30 s. While open, rows stay `pending` and attempts are not counted, so an outage never turns them `dead`.

**Rate limit:** one token bucket in the worker at **80 requests/s**, shared by sends, retries, probes and catch-up queries. Run one active worker. Adding workers requires a shared limiter first.

### During the outage

Portal users keep working. Every edit is committed with its outbox row in Postgres, so it survives restarts. Nothing is held only in memory.

### Recovery, in this order

1. **Catch up first.** Query Salesforce for records modified since the watermark (outage start, minus 5 min overlap). For each field whose value differs from `sf_value`, apply it through the section 7 rule with `source = reconcile`.
2. **Then drain** the outbox, oldest first. Fields that Salesforce won in step 1 now match `sf_value` and are skipped.

Draining first would overwrite newer sales edits whose webhooks we never received. The same catch-up also runs every 15 minutes to repair silently lost webhooks.

**Limit of catch-up:** it sees only the latest value and the record's last-modified time and user, not each field's. Intermediate edits are missing from our history, and a field may be judged newer than it was. If Salesforce field history is available, use it (open question).

### Arithmetic

Worst case: portal stays at peak (10 edits/s) for all 6 hours, with no merging of edits.

```text
backlog            = 10 edits/s x 21,600 s           = 216,000 calls
net drain rate     = 80 calls/s - 10 new edits/s     = 70 calls/s
drain time         = 216,000 / 70                    = 3,086 s  = 51.4 min
if no new edits    = 216,000 / 80                    = 2,700 s  = 45 min

catch-up queries   = 216,000 changed records / 2,000 = 108 calls = 1.4 s of rate budget
```

Merging edits per record only shortens the drain. The 1.4 s is API budget, not database processing time. Without a query API (A3), reading all records one by one takes 5,000,000 / 80 = 62,500 s = 17.4 hours.

The 30-second target does not apply during catch-up. New edits wait behind the backlog (oldest first).

## 11. Three numbers to watch

| Metric | Call someone when |
|---|---|
| Age of the oldest `pending` outbox row | over 5 min while the breaker is closed, or breaker open over 15 min |
| Webhook lag (`commit time - occurredAt`), p99 | over 30 s for 5 min |
| Count of `dead` outbox rows | above 0 |

## 12. Left out of this version

Deletes and merges, Salesforce login screens, portal UI, a second region, load tests against real Salesforce, batch/composite APIs, multiple active workers, and history pruning.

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
| 1 | Migrations for section 4 | Fresh database migrates with one command | `Add schema for records, field state, history, inbox, outbox` |
| 2 | Merge rule (section 7) | Unit tests: newer wins, older is kept in history, different fields both survive, tie goes to Salesforce | `Add per-field last-writer-wins merge` |
| 3 | Webhook endpoint (section 5) | Bad signature is `401`; duplicate changes nothing; older event cannot overwrite; contact before customer works | `Accept signed webhooks idempotently` |
| 4 | Portal save (section 6) | Record and outbox row commit or roll back together; same-field clash is `409` | `Save portal edits with a transactional outbox` |
| 5 | Sync worker (section 6) | Create gets an `sf_id`; a retried create makes one record | `Send outbox rows to Salesforce` |
| 6 | Loop and repair rules (sections 7, 9) | Echo creates no outbox row; late sales edit is pushed back once | `Suppress echoes and repair overwritten values` |
| 7 | Retries, limiter, breaker (section 10) | Calls never exceed the configured cap; pending rows survive a restart with the fake CRM down | `Handle failures, rate limit and outages` |
| 8 | Catch-up (section 10) | A sales edit made during an outage with no webhook survives the drain | `Reconcile missed edits before draining` |
| 9 | Metrics (section 11) and a one-command demo | `npm install` then `npm run demo` shows duplicate, out-of-order, loop and outage | `Add metrics and demo` |
