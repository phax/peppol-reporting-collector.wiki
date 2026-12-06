# ADR 0010 - Reporting runs as a state machine with database leases

Status: Proposed

## Context

* The collector must run in HA mode (owner, Q5 of the discussion): several instances, one database (PostgreSQL, MySQL or MongoDB, [[ADR 0007|ADR-0007-Database-Access]]).
* phoss AP has no lock for its reporting scheduler; it relies on `peppol.reporting.schedule.enabled=true` on exactly one instance. For its other jobs it claims work with conditional `UPDATE ... WHERE status = ... AND next_retry_dt <= ?` and `SELECT ... FOR UPDATE SKIP LOCKED`, without leader election.
* A report run has several steps with side effects (store report, hand it over to the sending AP or to Redis); an instance can die in between.
* peppol-reporting-support's storage is insert-only and keeps no status ([[ADR 0008|ADR-0008-Report-Storage]]).

## Decision

* Every report is a row (MongoDB: a document) in `rc_run` ([[Data Model|Data-Model]]), unique by (period, report type, generation). TSR and EUSR are independent runs.
* States and transitions:

![Run states](images/run-states.png)

| State | Meaning | Next |
|-------|---------|------|
| `PLANNED` | Created by the scheduler or an operator | build → `CREATED` or `INVALID` |
| `CREATED` | Report built, valid, stored | → `SUBMITTING` (unless `hold`, and only when the previous generation of the same report type is final, [[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) |
| `INVALID` | Schematron errors; report stored with `repvalid = false`, never sent | final, alert |
| `SUBMITTING` | Message ID stored, hand-over in progress, refused or unclear | → `HANDED_OVER` |
| `HANDED_OVER` | The sending profile handed the report over ([[ADR 0017\|ADR-0017-Sending-Profiles]]), e.g. phoss AP answered 200 or 422 ([[ADR 0009\|ADR-0009-Sending-Profile-phoss-AP]]) or the element was pushed to the Redis out list ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]); the delivery status of the AP is kept apart from the state | final |
| `FAILED` | A replacement that was not handed over before the deadline ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) | final, alert |

* **No leader.** Every instance runs the same worker loop (default every minute):
  1. Claim one due run: `UPDATE rc_run SET lease_owner = ?, lease_until = now + lease WHERE id = ? AND state IN (...) AND (lease_until IS NULL OR lease_until < now) AND (next_attempt_dt IS NULL OR next_attempt_dt <= now)`; exactly one instance gets 1 affected row.
     With MongoDB the same filter and update go into one `findOneAndUpdate` on `rc_run`, which is atomic per document; exactly one instance gets the document back.
  2. Do one step, write the new state with `... WHERE id = ? AND lease_owner = ?`, release or extend the lease.
  3. A step that fails sets `last_error`, `attempt_count`, `next_attempt_dt` (exponential back-off: 1 minute, doubled with every failed attempt, at most 1 hour; no limit on the attempts, the run stays visible with its error) and releases the lease. A successful step clears `last_error` and `next_attempt_dt` and keeps `attempt_count`; for `INVALID`, `last_error` holds the first 20 validation errors.
  4. A pass processes due runs until none is due, at most 100. Every write of a step has `lease_owner = ?` as condition; if it changes no row, the lease was lost, the result is dropped and logged (a stored report stays unlinked, which the insert-only storage allows).
* An instance that dies leaves an expired lease; another instance continues from the stored state. Each step is safe to repeat:
  * `PLANNED` → building again only creates another stored report (insert-only storage) - acceptable, the UI shows the latest.
  * `SUBMITTING` → `sendReport` of the profile again with the same message ID; a second transmission of the identical report is accepted ([[ADR 0009|ADR-0009-Sending-Profile-phoss-AP]], [[ADR 0015|ADR-0015-Redis-Report-Hand-off]]).
* The instance ID (`lease_owner`) is configurable and defaults to host name plus a random suffix created at start.
* Operator actions in the UI (start a run for a period, release a held run, new generation after `INVALID` / `FAILED` / for a replacement) only insert or update rows; the worker does the work.

## Alternatives considered

* **ShedLock** or a similar library: covers "only one runs the cron", not the resumable multi-step state; it would add a dependency next to ph-db.
* **Static flag on one instance** (phoss AP style): no failover.
* **Quartz with JDBC job store**: heavy, another schema.

## Consequences

* The monthly trigger is just "insert the runs of the previous month", idempotent through the unique key; it can run on every instance.
* The lease length must be longer than the longest step (report creation for a large month, a synchronous AS4 send in the AP); default 10 minutes. While a step runs, a heartbeat thread of the instance extends the lease every `lease / 3` (`... SET lease_until = ? WHERE id = ? AND lease_owner = ?`); this also covers a request that blocks during a synchronous AS4 send. If the extension finds no row, the lease was lost: the step's result is not written, and the run continues on the instance that holds it.
  The heartbeat runs on one daemon thread per instance; it also covers the delivery status queries. The tests run two workers on one database (each run is built and handed over exactly once), let an instance die with a claimed run (another one continues after the lease, with the stored message ID), block a hand-over for longer than the lease (the other instance cannot claim the run) and let an instance lose its lease while it waits (its result is not written).
* The run state ends at `HANDED_OVER` (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q13). A sending profile with a status query adds the AP's delivery status (`rc_run.delivery_status`) for the display and the replacement gate only; it never changes the state and never triggers a resend (owner decision, 2026-12-03, Q29, [[ADR 0017|ADR-0017-Sending-Profiles]]). The status queries are claimed like a step, so only one instance queries a run at a time.
