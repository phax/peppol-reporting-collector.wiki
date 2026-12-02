# ADR 0008 - Report storage with peppol-reporting-support

Status: Accepted (owner request, 2026-12-02: "use peppol-ap-support for the storage of the created reports")

## Context

`peppol-reporting-support` (peppol-ap-support 2.5.0) is what phoss AP uses for its own reports:

* `PeppolReportingSupport (IPeppolReportStorage)`
  * `validateAndStorePeppolTSR10 (TransactionStatisticsReportType, Consumer <String>)` and `validateAndStorePeppolEUSR11 (EndUserStatisticsReportType, Consumer <String>)`: marshal with XSD check, Schematron check (`TransactionStatisticsReportValidator.getSchematronTSR_1 ()`, `EndUserStatisticsReportValidator.getSchematronEUSR_1 ()`), store the XML **with a validity flag** (an invalid report is stored too), return `ESuccess`.
  * `sendPeppolReport (YearMonth, EPeppolReportType, String, IPeppolReportSenderCallback)`: sets document type and process of TSR 1.0 / EUSR 1.1, calls the callback, stores the returned sending report; if the callback throws, nothing is stored and `FAILURE` is returned.
* `IPeppolReportStorage` is **write-only and insert-only**: `storePeppolReport (PeppolReportData)`, `storePeppolReportingSendingReport (PeppolReportSendingReportData)`.
* Implementations: SQL (`PeppolReportStorageSQL` with `PeppolReportSQLHandler`, config prefix `peppol.report.jdbc.*` / `peppol.report.flyway.*`, tables `peppol_report` and `peppol_sending_report` without keys), MongoDB, XML files.
* The report building itself is not part of it; the caller builds the JAXB objects with peppol-reporting (`TransactionStatisticsReport.builder ()`, `EndUserStatisticsReport.builder ()`, accumulators).

## Decision

* The collector stores every created report and every sending report through `PeppolReportingSupport` in the store of the deployment ([[ADR 0007|ADR-0007-Database-Access]]):
  * PostgreSQL / MySQL: `PeppolReportStorageSQL` in the collector database, schema `report` (the same layout as phoss AP);
  * MongoDB: `PeppolReportStorageMongoDB` in the collector database, collections `peppol-reports` and `peppol-reporting-sending-reports`.
* The run state ([[ADR 0010|ADR-0010-Reporting-Runs-and-HA]]) is kept separately in `rc_run`, because the storage has no keys, no status and no read API.
* The validation result returned by `validateAndStorePeppolTSR10` / `validateAndStorePeppolEUSR11` decides between the states `CREATED` and `INVALID`.
* The transmission goes through `sendPeppolReport` with an `IPeppolReportSenderCallback` that calls the sending API ([[ADR 0009|ADR-0009-Transmission-via-HTTP]]) or pushes to Redis ([[ADR 0015|ADR-0015-Redis-Report-Hand-off]]), so the sending report is stored the standard way.
* File storage is not offered in v1.

## Consequences

* Gaps that are fixed upstream rather than worked around ([[Upstream Tasks|Upstream-Tasks]]):
  * U3: read access to stored reports (list per period, read XML) for the UI and for linking a run to its report.
  * U4: `PeppolReportData.getAsMicroElement` / `PeppolReportSendingReportData.getAsMicroElement` write the month as a second `ReportType` element instead of `ReportMonth` (affects only the file storage).
  * U5: `PeppolReportStorageSQL` (and `PeppolReportStorageMongoDB` for an unacknowledged insert) throws `IllegalStateException` instead of returning `FAILURE`; the collector catches it until then.
* Until U3 is available, the UI reads the two tables / collections directly in read-only mode (documented as a temporary measure).
