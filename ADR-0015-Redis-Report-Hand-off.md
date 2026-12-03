# ADR 0015 - Sending profile `redis`: hand-off through a Redis list (LPUSH, no feedback)

Status: Accepted (owner, 2026-12-02: "LPUSH for sending the reports", "hand-off only, no feedback"; duplicate contract Q20; message format Q19 "as proposed"; 2026-12-03: a sending profile without status - "we have to trust", [[ADR 0017|ADR-0017-Sending-Profiles]]; Q31: every replacement needs the operator's confirmation)

## Context

* As an alternative to phoss AP ([[ADR 0009|ADR-0009-Sending-Profile-phoss-AP]]), the collector shall be able to place the created reports into Redis, from where another component sends them.
* Redis has no `BLPUSH` command; pushing never blocks. The push is `LPUSH` (or `RPUSH`); the blocking commands are only on the reading side (`BLPOP`, `BRPOP`, `BLMOVE`).
* phoss AP has no Redis support today; the consumer is outside the collector and is not specified here.
* The owner decided: the collector only hands the report over; delivery tracking is out of scope for this profile.

![Redis flows](images/redis-flows.png)

## Decision

* Built-in sending profile with the ID `redis`, selected with `peppol.collector.sending.profile=redis` ([[ADR 0017|ADR-0017-Sending-Profiles]]).
* `sendReport` does an `LPUSH` to `<prefix>out` (default `peppol:collector:out`) and returns a sending report text ("Handed over to Redis list ... with message ID ... at ..."), which peppol-reporting-support stores as the sending report ([[ADR 0008|ADR-0008-Report-Storage]]).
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
  * Document type and process are the values `PeppolReportingSupport.sendPeppolReport` passes to the callback (`getURIEncoded ()`); sender, receiver and C1 country as in [[ADR 0009|ADR-0009-Sending-Profile-phoss-AP]].
* Run states: `CREATED` → `SUBMITTING` (message ID saved) → `LPUSH` → **`HANDED_OVER`** (final), as with every profile.
* `isStatusQuerySupported ()` is `false`: the collector trusts the consumer. The dashboard shows "handed over, delivery not tracked", and every replacement needs the operator's confirmation ([[ADR 0011|ADR-0011-Schedule-and-Late-Items]]).

![Run states](images/run-states.png)

* Recovery: a run found in `SUBMITTING` after a crash is pushed **again with the same message ID** - the collector cannot see whether the consumer already took the first one. The consumer contract therefore says: ignore a message ID that was already processed (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q20).

## Consequences

* Simple, no dependency on a specific AP product; any AP or bridge that reads the list can send the reports.
* The collector cannot detect a failed transmission; the dashboard shows `HANDED_OVER` without a delivery status.
* Redis persistence and ACLs as in [[ADR 0014|ADR-0014-Redis-Ingestion]]; the consumer's Redis user needs `+brpop` on the out list only.
* A phoss AP consumer for this list would be a new phoss AP feature ([[Upstream Tasks|Upstream-Tasks]] U11, optional); with phoss AP the profile `phoss-ap` is the direct way.
