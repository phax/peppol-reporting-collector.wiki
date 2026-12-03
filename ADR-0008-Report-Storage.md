# ADR 0008 - Report storage with peppol-reporting-support

Status: Accepted (owner request, 2026-12-02: "use peppol-ap-support for the storage of the created reports")

## Context

`peppol-reporting-support` (peppol-ap-support 2.5.0; 2.6.0 is pushed, not yet released) is what phoss AP uses for its own reports:

* `PeppolReportingSupport (IPeppolReportStorage)`
  * `validateAndStorePeppolTSR10 (TransactionStatisticsReportType, Consumer <String>)` and `validateAndStorePeppolEUSR11 (EndUserStatisticsReportType, Consumer <String>)`: marshal with XSD check, Schematron check (`TransactionStatisticsReportValidator.getSchematronTSR_1 ()`, `EndUserStatisticsReportValidator.getSchematronEUSR_1 ()`), store the XML **with a validity flag** (an invalid report is stored too), return `ESuccess`.
    `FAILURE` means any of: empty XML after marshalling, Schematron errors, or the storage failed - the return value alone does not tell which.
  * `sendPeppolReport (YearMonth, EPeppolReportType, String, IPeppolReportSenderCallback)`: sets document type and process of TSR 1.0 / EUSR 1.1, calls the callback, stores the returned sending report; if the callback throws, nothing is stored and `FAILURE` is returned. `FAILURE` is also returned when the callback succeeded but storing the sending report failed.
* `IPeppolReportStorage` is **insert-only**: `storePeppolReport (PeppolReportData)`, `storePeppolReportingSendingReport (PeppolReportSendingReportData)`. Since 2.6.0 storage failures are returned as `ESuccess.FAILURE`, never thrown ([peppol-ap-support#7](https://github.com/phax/peppol-ap-support/issues/7)); the insert does not return the ID of the new entry.
* Since 2.6.0 every backend also implements `IPeppolReportStorageReader` ([peppol-ap-support#5](https://github.com/phax/peppol-ap-support/issues/5)): `getAllPeppolReports (YearMonth, EPeppolReportType)` and `getAllPeppolReportingSendingReports (...)` return `PeppolReportInfo` / `PeppolReportSendingReportInfo` (opaque ID, type, period, creation time, validity flag or "has content"), newest first, `null` on a read error; `getPeppolReport (String sID)` / `getPeppolReportingSendingReport (String sID)` return the full data. `forEachPeppolReportInfo` / `forEachPeppolReport` (and the same for sending reports) hand out the entries one by one, newest first, without keeping all in memory; `getAll...` are default methods on top of them. IDs: SQL column `id` (new Flyway migration `V3` for all database types), MongoDB `_id` in hex, file path for the file storage.
* Implementations: SQL (`PeppolReportStorageSQL` with `PeppolReportSQLHandler`, config prefix `peppol.report.jdbc.*` / `peppol.report.flyway.*`, tables `peppol_report` and `peppol_sending_report` without keys), MongoDB, XML files.
* The report building itself is not part of it; the caller builds the JAXB objects with peppol-reporting (`TransactionStatisticsReport.builder ()`, `EndUserStatisticsReport.builder ()`, accumulators).

## Decision

* The collector stores every created report and every sending report through `PeppolReportingSupport` in the store of the deployment ([[ADR 0007|ADR-0007-Database-Access]]):
  * PostgreSQL / MySQL: `PeppolReportStorageSQL` in the collector database, schema `report` (the same layout as phoss AP);
  * MongoDB: `PeppolReportStorageMongoDB` in the collector database, collections `peppol-reports` and `peppol-reporting-sending-reports`.
* The run state ([[ADR 0010|ADR-0010-Reporting-Runs-and-HA]]) is kept separately in `rc_run`, because the storage keeps no status.
* The collector passes the storage wrapped in a small **recording decorator** (`IPeppolReportStorage` delegating to the real one) that remembers, per call, the `PeppolReportData` / `PeppolReportSendingReportData` handed in and the storage result. With it the worker tells the `FAILURE` cases apart:
  * report stored with `isReportValid () = false` → state `INVALID`;
  * storage failed, or nothing reached the storage (empty XML) → the step failed, the run stays `PLANNED` and is retried with back-off;
  * report stored and valid → `CREATED`, and `rc_run.report_creation_dt` is set to the creation time of the stored `PeppolReportData`.
* **Link run → report**: the UI finds the report of a run with `forEachPeppolReportInfo (period, type, ...)` and the entry whose creation time equals `rc_run.report_creation_dt`, then reads it with `getPeppolReport (ID)`. The same works for the sending report with `rc_run.submitted_dt`.
* The transmission goes through `sendPeppolReport` with an `IPeppolReportSenderCallback` that calls the sending API ([[ADR 0009|ADR-0009-Transmission-via-HTTP]]) or pushes to Redis ([[ADR 0015|ADR-0015-Redis-Report-Hand-off]]), so the sending report is stored the standard way. If the callback succeeded but the sending report could not be stored, the run still becomes `HANDED_OVER` (the report is with the AP) and the log warns.
* File storage is not offered in v1.

## Consequences

* Gaps that are fixed upstream rather than worked around ([[Upstream Tasks|Upstream-Tasks]]):
  * U3: read access to stored reports - done in 2.6.0 (`IPeppolReportStorageReader`).
  * U4: the file storage wrote the month as a second `ReportType` element - fixed in 2.6.0 (`ReportMonth`); not relevant for the collector.
  * U5: SQL and MongoDB storage threw `IllegalStateException` - fixed in 2.6.0 (`ESuccess.FAILURE`).
* The collector needs **peppol-ap-support 2.6.0** or later; the UI uses the reader interface only and never reads the report tables / collections directly.
* The report storage's own Flyway migration `V3` adds the `id` columns on the first start with 2.6.0.
