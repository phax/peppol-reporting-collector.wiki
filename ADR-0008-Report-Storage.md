# ADR 0008 - Report storage with peppol-reporting-support

Status: Accepted (owner request, 2026-12-02: "use peppol-ap-support for the storage of the created reports")

## Context

`peppol-reporting-support` (peppol-ap-support 2.5.0; 2.6.0 is pushed, not yet released, and is incompatible with 2.5.0 in these methods) is what phoss AP uses for its own reports:

* `PeppolReportingSupport (IPeppolReportStorage)`
  * `validateAndStorePeppolTSR10 (TransactionStatisticsReportType, Consumer <String>)` and `validateAndStorePeppolEUSR11 (EndUserStatisticsReportType, Consumer <String>)`: marshal with XSD check, Schematron check (`TransactionStatisticsReportValidator.getSchematronTSR_1 ()`, `EndUserStatisticsReportValidator.getSchematronEUSR_1 ()`), store the XML **with a validity flag** (an invalid report is stored too).
    Since 2.6.0 they return a `PeppolReportStoringResult`: state `EPeppolReportStoringState` (`VALID_STORED`, `INVALID_STORED`, `SERIALISATION_FAILED`, `STORAGE_FAILED`) and the storage ID of the report ([peppol-ap-support#8](https://github.com/phax/peppol-ap-support/issues/8)); up to 2.5.0 they returned `ESuccess`, and `FAILURE` did not tell the cause.
  * `sendPeppolReport (YearMonth, EPeppolReportType, String, IPeppolReportSenderCallback)`: sets document type and process of TSR 1.0 / EUSR 1.1, calls the callback, stores the returned sending report. Since 2.6.0 it returns a `PeppolReportSendingResult`: state `EPeppolReportSendingState` (`SENT_STORED`, `SENDING_FAILED` if the callback threw - nothing is stored then, `SENT_STORAGE_FAILED`: "the report was sent and must not be sent again") and the storage ID of the sending report.
* `IPeppolReportStorage` is **insert-only**: `storePeppolReport (PeppolReportData)`, `storePeppolReportingSendingReport (PeppolReportSendingReportData)`. Since 2.6.0 they return the storage ID of the new entry, or `null` if storing failed; failures are never thrown ([peppol-ap-support#7](https://github.com/phax/peppol-ap-support/issues/7), [#8](https://github.com/phax/peppol-ap-support/issues/8)).
* Since 2.6.0 every backend also implements `IPeppolReportStorageReader` ([peppol-ap-support#5](https://github.com/phax/peppol-ap-support/issues/5)): `getAllPeppolReports (YearMonth, EPeppolReportType)` and `getAllPeppolReportingSendingReports (...)` return `PeppolReportInfo` / `PeppolReportSendingReportInfo` (opaque ID, type, period, creation time, validity flag or "has content"), newest first, `null` on a read error; `getPeppolReport (String sID)` / `getPeppolReportingSendingReport (String sID)` return the full data. `forEachPeppolReportInfo` / `forEachPeppolReport` (and the same for sending reports) hand out the entries one by one, newest first, without keeping all in memory; `getAll...` are default methods on top of them. IDs: SQL column `id` (new Flyway migration `V3` for all database types), MongoDB `_id` in hex, file path for the file storage.
* Implementations: SQL (`PeppolReportStorageSQL` with `PeppolReportSQLHandler`, config prefix `peppol.report.jdbc.*` / `peppol.report.flyway.*`, tables `peppol_report` and `peppol_sending_report` without keys), MongoDB, XML files.
* The report building itself is not part of it; the caller builds the JAXB objects with peppol-reporting (`TransactionStatisticsReport.builder ()`, `EndUserStatisticsReport.builder ()`, accumulators).

## Decision

* The collector stores every created report and every sending report through `PeppolReportingSupport` in the store of the deployment ([[ADR 0007|ADR-0007-Database-Access]]):
  * PostgreSQL / MySQL: `PeppolReportStorageSQL` in the collector database, schema `report` (the same layout as phoss AP);
  * MongoDB: `PeppolReportStorageMongoDB` in the collector database, collections `peppol-reports` and `peppol-reporting-sending-reports`.
* The run state ([[ADR 0010|ADR-0010-Reporting-Runs-and-HA]]) is kept separately in `rc_run`, because the storage keeps no status.
* The worker maps the result types of 2.6.0 ([peppol-ap-support#8](https://github.com/phax/peppol-ap-support/issues/8), requested by owner decision, 2026-12-03):
  * `INVALID_STORED` → state `INVALID`, `rc_run.report_id` = the storage ID;
  * `SERIALISATION_FAILED` or `STORAGE_FAILED` → the step failed, the run stays `PLANNED` and is retried with back-off;
  * `VALID_STORED` → `CREATED`, `rc_run.report_id` = the storage ID;
  * `SENDING_FAILED` → stays `SUBMITTING`; `SENT_STORED` → `HANDED_OVER`, `rc_run.sending_report_id` = the storage ID; `SENT_STORAGE_FAILED` → `HANDED_OVER` with a warning, never sent again.
* **Link run → report**: `getPeppolReport (rc_run.report_id)` and `getPeppolReportingSendingReport (rc_run.sending_report_id)` of `IPeppolReportStorageReader`.
* The transmission goes through `sendPeppolReport` with an `IPeppolReportSenderCallback` adapter around the configured sending profile ([[ADR 0017|ADR-0017-Sending-Profiles]]), so the sending report is stored the standard way. The adapter keeps the profile's own result (handed over or not, error text) for `rc_run`, because `SENDING_FAILED` carries no detail; it throws when the profile did not hand the report over.
* File storage is not offered in v1.
* Memory and size, from the load test of peppol-reporting 5.0.1 ([[Upstream Tasks|Upstream-Tasks]] U13, README "Sizing guidance"; 7 document types, 20 countries, 500 other service providers):

  | Items per month | Distinct end users | EUSR heap | EUSR XML | TSR heap | TSR XML |
  |-----------------|--------------------|-----------|----------|----------|---------|
  | 100 000 | 10 000 | 4 MB | 140 KB | 2 MB | 10 MB |
  | 1 000 000 | 100 000 | 28 MB | 141 KB | 5 MB | 25 MB |
  | 10 000 000 | 1 000 000 | 328 MB | 142 KB | 8 MB | 37 MB |

  * The EUSR accumulator needs about 350 bytes per distinct end user (before 5.0.1 about 1.3 KB); the collector needs peppol-reporting 5.0.1 for this too. The heap figures go into the operator documentation.
  * The TSR XML grows with the number of distinct combinations of other service provider, document type, process and countries, and can exceed 16 MB. The report and the sending report are each held as a `String` during validation, storage and hand-over.
  * **Storage limit**: MySQL stores the report in `MEDIUMTEXT` (at most 16 777 215 bytes, migration `V2` of peppol-reporting-support), and `PeppolReportStorageMongoDB` stores the XML inline in a document (BSON limit 16 MB). A TSR above 16 MB therefore cannot be stored on MySQL or MongoDB; PostgreSQL (`text`) is not affected. Requirement (owner, 2026-12-03, [[Open Questions|Open-Questions]] Q36): "We need 100mb at least for Peppol" - every storage must accept a report of at least 100 MB. Needs a fix in peppol-ap-support ([[Upstream Tasks|Upstream-Tasks]] U15, [peppol-ap-support#9](https://github.com/phax/peppol-ap-support/issues/9)) before slice 2 (MySQL, MongoDB).
  * Fix (owner decision, 2026-12-03, Q37): GZip the payload in **every** storage, with an indicator per entry so that older plain entries stay readable; on SQL the indicator columns go into the not yet released migration `V3` of peppol-reporting-support. Measured on the load-test TSRs: 26.5 MB → 0.41 MB (1M items) and 38.7 MB → 0.64 MB (10M items) at the default level, a ratio of about 60, under 0.15 s; a 100 MB report would need a ratio of only 7 to fit in 16 MB. It also avoids the MySQL `max_allowed_packet` limit (64 MB by default). Cost: binary column / field, a "compressed" flag for existing plain rows, no direct reading of the XML in the database. Until then a failed storage keeps the run in `PLANNED` with `STORAGE_FAILED`, so it is visible on the dashboard and not lost.

## Consequences

* Gaps that are fixed upstream rather than worked around ([[Upstream Tasks|Upstream-Tasks]]):
  * U3: read access to stored reports - done in 2.6.0 (`IPeppolReportStorageReader`).
  * U4: the file storage wrote the month as a second `ReportType` element - fixed in 2.6.0 (`ReportMonth`); not relevant for the collector.
  * U5: SQL and MongoDB storage threw `IllegalStateException` - fixed in 2.6.0.
  * U14: no storage ID and no failure cause - done in 2.6.0 (`PeppolReportStoringResult`, `PeppolReportSendingResult`).
* The collector needs **peppol-ap-support 2.6.0** or later; the UI uses the reader interface only and never reads the report tables / collections directly.
* The report storage's own Flyway migration `V3` adds the `id` columns on the first start with 2.6.0.
