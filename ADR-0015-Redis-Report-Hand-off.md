# ADR 0015 - Report hand-off through a Redis list (LPUSH, no feedback)

Status: Accepted (owner, 2026-12-02: "LPUSH for sending the reports", "hand-off only, no feedback"; duplicate contract Q20; message format Q19 "as proposed")

## Context

* As an alternative to the HTTP sending API ([[ADR 0009|ADR-0009-Transmission-via-HTTP]]), the collector shall be able to place the created reports into Redis, from where another component sends them.
* Redis has no `BLPUSH` command; pushing never blocks. The push is `LPUSH` (or `RPUSH`); the blocking commands are only on the reading side (`BLPOP`, `BRPOP`, `BLMOVE`).
* phoss AP has no Redis support today; the consumer is outside the collector and is not specified here.
* The owner decided: the collector only hands the report over; delivery tracking is out of scope for this mode.

![Redis flows](images/redis-flows.png)

## Decision

* Transmission mode per deployment: `peppol.collector.transmission.mode` = `http` (default) or `redis`.
* In `redis` mode the `IPeppolReportSenderCallback` given to `PeppolReportingSupport.sendPeppolReport` does an `LPUSH` to `<prefix>out` (default `peppol:collector:out`) and returns a sending report text ("Handed over to Redis list ... with message ID ... at ..."), which peppol-reporting-support stores as the sending report ([[ADR 0008|ADR-0008-Report-Storage]]).
* A consumer reads with `BRPOP` to get the reports in the order they were created (FIFO); with `BLPOP` it would get the newest first.
* Element format, JSON, version 1 (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q19: "as proposed"); the payload is the report XML as a string, without SBDH:

```json
{
  "version":1,
  "messageid":"8c1f0c8e-3a0f-4c39-9d43-2c1b7f6c0a51",
  "reporttype":"tsr10",
  "period":"2026-11",
  "generation":1,
  "senderid":"iso6523-actorid-upis::0242:000123",
  "receiverid":"iso6523-actorid-upis::9925:be0848934496",
  "doctypeid":"<URI-encoded document type identifier of TSR 1.0 or EUSR 1.1>",
  "processid":"<URI-encoded process identifier urn:fdc:peppol.eu:edec:bis:reporting:1.0>",
  "c1cc":"AT",
  "createddt":"2026-12-02T06:07:12.345Z",
  "payload":"<TransactionStatisticsReport ...>...</TransactionStatisticsReport>"
}
```

  * `messageid` is created by the collector and saved in `rc_run.sbdh_instance_id` before the push; the consumer should use it as SBDH instance ID.
  * Document type and process are the values `PeppolReportingSupport.sendPeppolReport` passes to the callback (`getURIEncoded ()`); sender, receiver and C1 country as in [[ADR 0009|ADR-0009-Transmission-via-HTTP]].
* Run states: `CREATED` → `SUBMITTING` (message ID saved) → `LPUSH` → **`HANDED_OVER`** (final), as in HTTP mode. No status polling.

![Run states](images/run-states.png)

* Recovery: a run found in `SUBMITTING` after a crash is pushed **again with the same message ID** - the collector cannot see whether the consumer already took the first one. The consumer contract therefore says: ignore a message ID that was already processed (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q20).

## Consequences

* Simple, no dependency on a specific AP product; any AP or bridge that reads the list can send the reports.
* The collector cannot detect a failed transmission (in neither mode); the dashboard shows `HANDED_OVER`.
* Redis persistence and ACLs as in [[ADR 0014|ADR-0014-Redis-Ingestion]]; the consumer's Redis user needs `+brpop` on the out list only.
* A phoss AP consumer for this list would be a new phoss AP feature ([[Upstream Tasks|Upstream-Tasks]] U11, optional).
