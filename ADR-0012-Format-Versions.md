# ADR 0012 - Handling of format versions

Status: Proposed

## Context

* Envelope, submission response and item carry independent `version` fields, all `1` in peppol-reporting 5.0.0; reading another version throws `IllegalArgumentException`.
* The owner expects changes of the Peppol Reporting requirements after the MLS outcome from OpenPeppol, which will lead to a new `PeppolReportingItem` JSON version. No timeline is known; v1 supports item version 1 only (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q15: "v1 for now").
* APs and collector are upgraded independently (discussion: "check compatibility between supported API/envelope and item JSON versions rather than require identical application versions"; owner: "a strategy needs to be definable how to deal with old data layouts").
* TSR 1.0 and EUSR 1.1 are fixed by the report types of peppol-reporting-support (`EPeppolReportType`: `tsr10`, `eusr11`).

## Decision

* The collector accepts exactly the versions that its peppol-reporting dependency can read. An unsupported envelope version → 400 `{"error":"Unsupported envelope version X"}`; an unsupported item version → the item is rejected with that reason (whole envelope 400).
* The stored item keeps its JSON version (`rc_item.item_version`).
* When a new item version appears:
  1. update peppol-reporting in the collector first (it reads old and new versions, if peppol-reporting supports both),
  2. extend `rc_item` with a Flyway migration; columns for new fields are nullable,
  3. document per release which versions are accepted, in the release notes,
  4. then upgrade the APs.
* A new TSR / EUSR version becomes a new report type in peppol-reporting-support; a run always records its `report_type`.
* `/ready` and the dashboard show the supported versions.

## Consequences

* "Collector first, APs second" is the upgrade rule for operators.
* Support for an old item version is dropped only in a major release of the collector.
