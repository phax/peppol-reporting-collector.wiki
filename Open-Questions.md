# Open Questions

## Decided

| Question | Decision |
|----------|----------|
| Separate repository or module of peppol-reporting / peppol-ap-support | Separate repository ([[ADR 0001\|ADR-0001-Separate-Application]]) |
| Application framework | Spring Boot with ph-oton, Java 21 ([[ADR 0002\|ADR-0002-Spring-Boot-and-ph-oton]]) |
| Multi-tenant | No: one Seat ID per deployment, many sources ([[ADR 0003\|ADR-0003-One-Seat-ID-per-Deployment]]) |
| mTLS with the AP certificate | Not possible (no `clientAuth` key usage); `X-Token` over HTTPS |
| Push or pull | Push from the AP, item by item or in batches of at most 100 |
| Item ID | The AP's transaction ID, as phoss AP passes it to `storeReportingItem` |
| Batch semantics | All or nothing, rejected items listed with a reason |
| Who stores the created reports | The collector, with peppol-reporting-support ([[ADR 0008\|ADR-0008-Report-Storage]]) |
| Who sends | A phoss AP (default), or any consumer of a Redis list |
| Redis ingestion | Redis lists, the collector takes elements with `BLPOP` ([[ADR 0014\|ADR-0014-Redis-Ingestion]]) |
| Redis report hand-off | `LPUSH` into a list, hand-off only, no feedback ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]); Redis has no `BLPUSH` command |

## Open

| # | Question | Impact | Current assumption |
|---|----------|--------|--------------------|
| Q1 | Own item table in the collector, or extend `peppol-reporting-backend-sql` (item ID, source ID, unique key, duplicate signal in the SPI)? The task list in the discussion says "persist via the existing reporting backends". | [[ADR 0006\|ADR-0006-Item-Storage]] | Own table `rc_item` with the same columns; moving to the backend later stays possible |
| Q2 | What is the deadline for TSR / EUSR in the Peppol Reporting specification, and is day 2 of the month the right default? phoss AP limits the day to 1 to 15. | [[ADR 0011\|ADR-0011-Schedule-and-Late-Items]] | Same defaults as phoss AP |
| Q3 | Are replacement reports for a period allowed, and until when? | Replacement button, late items | Possible as a "new generation", button disabled until confirmed |
| Q4 | One token per source (proposed) or one token per deployment as in phorm / phoss AP? | [[ADR 0005\|ADR-0005-Authentication]] | One per source, created in the UI |
| Q5 | Receiver of the reports on the test network: `9915:helger` (as phoss AP) or configurable only? | [[ADR 0009\|ADR-0009-Transmission-via-phoss-AP]] | Configurable, default as phoss AP |
| Q6 | How long must the raw items (with end user IDs) and the reports be kept? | Retention job, data protection | Items: until the period is `DELIVERED` plus a configurable time (default 13 months); reports: forever |
| Q7 | Should the collector notify by e-mail or another channel on `INVALID`, `FAILED`, silent sources? | Phase 7 / 8 | Dashboard, log and `/ready` stay green; notification interface as a later extension |
| Q8 | Items with a document type that is not eligible for reporting: reject or accept and ignore? The client skips them anyway. | [[Ingest API\|Ingest-API]] | Reject with reason |
| Q9 | A duplicate (same source ID and item ID) with different content: ignore, or reject? | [[Ingest API\|Ingest-API]] | Ignore, first version wins, counted as duplicate |
| Q10 | Test database: Docker Compose (PostgreSQL, MySQL) or Testcontainers? | Phase 2 | Docker Compose, like peppol-reporting |
| Q11 | Configuration prefix `peppol.collector.` and package `com.helger.peppol.reportingcollector`? | All | As proposed |
| Q12 | German and English UI (as phorm-uploader) or English only? | Phase 7 | English only, text enums prepared so that German can be added |
| Q13 | Should the collector also accept the reporting status feedback (MLS) forwarded by phoss AP, or is polling `GET /api/outbound/status` enough? | [[ADR 0009\|ADR-0009-Transmission-via-phoss-AP]] | Polling |
| Q14 | What does phoss AP do with transactions whose item could not be submitted (collector down for longer than the retries)? | Completeness | Depends on [[Upstream Tasks\|Upstream-Tasks]] U6 |
| Q15 | Expected OpenPeppol changes after the MLS outcome (new `PeppolReportingItem` version) - timeline? | [[ADR 0012\|ADR-0012-Format-Versions]] | Version 1 only for now |
| Q16 | `BLPOP` loses an envelope if the collector dies between the pop and the commit. Accept, or use `BLMOVE` into a processing list plus `LREM` after the commit (no loss, needs a recovery job)? | [[ADR 0014\|ADR-0014-Redis-Ingestion]] | `BLPOP` as requested, gap documented |
| Q17 | One Redis list per source (ACL can bind a source to its key) or one shared list (`sourceid` from the envelope trusted)? | [[ADR 0014\|ADR-0014-Redis-Ingestion]] | One list per source |
| Q18 | Which component pushes to Redis on the AP side: a new backend in peppol-reporting (U10), or something phoss AP specific? | Source APs | New backend in peppol-reporting, usable by every AP |
| Q19 | Format of the send request in the out list (field names, payload as plain XML string or Base64)? Does a consumer exist already that dictates it? | [[ADR 0015\|ADR-0015-Redis-Report-Hand-off]] | JSON version 1 as proposed, XML as string |
| Q20 | After a crash in `SUBMITTING` the hand-off is pushed again with the same message ID; is "the consumer ignores a known message ID" an acceptable contract? | [[ADR 0015\|ADR-0015-Redis-Report-Hand-off]] | Yes |
