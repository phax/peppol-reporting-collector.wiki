# Upstream Tasks

Changes in other projects that this project depends on or that were found while designing it (state as of 2026-12-02, no issues created yet).
Each task names the phase of the [[Implementation Plan|Implementation-Plan]] it affects.

| # | Project | Task | Affects | Status |
|---|---------|------|---------|--------|
| U1 | peppol-reporting | README says the item ID of `PeppolReportingItemWithID` has max. 64 characters, the code has `MAX_LEN_ITEM_ID = 128`; align | Documentation, phase 3 | Open |
| U2 | peppol-reporting | Publish the collector protocol (endpoint semantics, status codes, retry rules) as an OpenAPI description next to the envelope classes, so that other collectors and clients can rely on it | Phase 3 | Open, optional |
| U3 | peppol-ap-support | Read access to stored reports: list reports and sending reports per period / type, read the XML (`IPeppolReportStorage` is write-only) | Phase 7 (UI) | Open |
| U4 | peppol-ap-support | `PeppolReportData.getAsMicroElement` and `PeppolReportSendingReportData.getAsMicroElement` write the month as a second `ReportType` element instead of `ReportMonth` (file storage only) | - | Open |
| U5 | peppol-ap-support | `PeppolReportStorageSQL` throws `IllegalStateException` on failure instead of returning `ESuccess.FAILURE` as the interface suggests | Phase 4 | Open |
| U6 | phoss-ap | Retry for transactions whose reporting item could not be stored (already on the task list of the discussion) - with the httpclient backend this happens whenever the collector is not reachable for longer than the client retries | Delivery completeness | Open (in the discussion's task list) |
| U7 | phoss-ap | Optional: refuse or deduplicate a second outbound submit with an already used SBDH instance ID (today only an index, no unique constraint) | [[ADR 0009\|ADR-0009-Transmission-via-phoss-AP]] | Open, optional |
| U8 | phoss-ap | Remote reporting mode: ship `peppol-reporting-backend-httpclient` (in the image or documented as runtime extension under `/ext`), document `peppol.reporting.backend=httpclient` with `peppol.reporting.schedule.enabled=false`; the endpoints `create-tsr`, `create-eusr`, `do-peppol-reporting` should answer with a clear error, because the httpclient backend has no `IPeppolReportingItemReader` | Source APs | Open |
| U9 | phoss-ap wiki | `Peppol-Specifics.md` names `peppol.reporting.senderid` (the code uses `peppol.owner.seatid`) and only the states `pending` / `reported` (missing `excluded`); `Configuration-Properties.md` says `peppol.reporting.schedule.day-of-month` is 1-31, the code allows 1-15 | Documentation | Open |
