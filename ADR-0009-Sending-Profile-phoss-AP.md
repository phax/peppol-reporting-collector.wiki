# ADR 0009 - Sending profile `phoss-ap`

Status: Accepted (owner decisions: 2026-12-02, [[Open Questions|Open-Questions]] Q13: "No polling needed - job of the AP"; 2026-12-03: "'send via phoss AP' is one implementation" of the sending profiles, [[ADR 0017|ADR-0017-Sending-Profiles]]; Q33: `/submit` only, with `custom1=peppol-reporting-collector`; Q34: status query timing); the remaining details below are proposed; implemented in phase 5 (2026-12-06)

Until 2026-12-03 this ADR described a generic, configurable HTTP sending API (method, URL template, headers, with or without SBDH, Q18). The owner dropped it in favour of sending profiles (Q28); the configurable variant is listed under "Alternatives considered" of [[ADR 0017|ADR-0017-Sending-Profiles]].

## Context

* The collector is not an AP: an AP sends the reports via AS4 ([[ADR 0001|ADR-0001-Separate-Application]]).
* Facts from phoss AP 0.15.0-SNAPSHOT (`OutboundController`, `/api/outbound`, protected by `X-Token` = `phase4.api.requiredtoken`):
  * `POST /api/outbound/submit/{senderID}/{receiverID}/{docTypeID}/{processID}/{c1CountryCode}` with the raw XML as body; "The AP creates the SBDH envelope from the path/query parameters". Optional `sbdhInstanceID` query parameter ("A random UUID-based identifier is generated when omitted"); optional `custom1` to `custom3` ("Stored with the transaction and returned by the status APIs").
  * The call is synchronous: the transaction is stored, then sent via AS4 in the same request.
    200 = "Document accepted and sent successfully", body `Phase4PeppolSendingReport` JSON; 400 = invalid identifiers or parameters; 401 = token; 404 = "Sending is disabled in the configuration".
    422 has two meanings (checked in `OutboundController` on 2026-12-06): either the transaction was stored and the first sending attempt failed - the body is the `Phase4PeppolSendingReport` JSON (it always has `phase4Version`) and the retry scheduler of the AP takes over - or the document was not accepted at all (`OutboundSubmitResult.failure` or `verificationRejected`: "No outbound transaction is created") - the body is `{"errorMessage": ...}`.
  * `GET /api/outbound/status/{sbdhInstanceID}?includeArchive=true` returns an `OutboundTransactionResponse` JSON (field `status`) or 404 "No outbound transaction with the given SBDH Instance ID".
  * `EOutboundStatus`: `pending`, `rejected` (failed optional verification, no sending attempt), `sending`, `sent` (sent via AS4, receipt confirmed), `failed` (retry scheduled), `recovering` (left behind by a stopped instance, retried), `permanently_failed` (max retries exhausted).
  * `outbound_transaction.sbdh_instance_id` has an index but **no unique constraint**: submitting the same SBDH instance ID twice creates two transactions.
* phoss AP's own reporting sends with sender `0242:<Seat ID without the 3-letter prefix>`, receiver `9925:be0848934496` in production or `9915:helger` in test, and C1 country `peppol.owner.countrycode`. Document type and process come from `PeppolReportingSupport.sendPeppolReport` (TSR 1.0, EUSR 1.1, process `urn:fdc:peppol.eu:edec:bis:reporting:1.0`).
* Per the TSR / EUSR specification, section 2.2.3, OpenPeppol processes only the latest report received for a period.

## Decision

Built-in profile with the ID `phoss-ap` (the default of `peppol.collector.sending.profile`), keys below `peppol.collector.sending.phoss-ap.` ([[Configuration]]).

### Sending

* `POST <url>/api/outbound/submit/{senderID}/{receiverID}/{docTypeID}/{processID}/{c1CountryCode}?sbdhInstanceID=<message ID>&custom1=peppol-reporting-collector`
  * Identifiers in URI-encoded form (`iso6523-actorid-upis::0242:...`), each path segment URL-encoded; body the report XML, `Content-Type: application/xml`; header `X-Token` from `peppol.collector.sending.phoss-ap.token` (secret, never logged).
  * The submit with an SBD (`/submit-sbd`) is not used: phoss AP builds the same SBDH from the parameters, and the collector needs no SBDH code.
* The **message ID** (UUID) is created by the collector and stored in `rc_run.sbdh_instance_id` with state `SUBMITTING` **before** the request; a repeated request uses the same ID.

| Answer | Result | Run state |
|--------|--------|-----------|
| 200 | Handed over; the response body is the sending report | `HANDED_OVER` |
| 422 with a sending report (`phase4Version` in the JSON body) | Handed over: the transaction is stored in phoss AP and its retry scheduler takes over; the body is the sending report | `HANDED_OVER` |
| 422 without a sending report | Not handed over: phoss AP created no transaction; the start of the body as `last_error` | stays `SUBMITTING`, retry after back-off |
| 400, 401, 404, 5xx | Not handed over, status code and the start of the body (at most 500 characters) as `last_error` | stays `SUBMITTING`, retry after back-off |
| Timeout, I/O error | Not handed over, unclear | as above; the next attempt sends again with the same message ID |

* A repeated request after an unclear outcome can make the AP send the same report twice. This is accepted: both transmissions carry the identical report, and OpenPeppol processes only the latest ([[Upstream Tasks|Upstream-Tasks]] U7 would avoid it).
* One endpoint per deployment (it may be a load balancer in front of an HA phoss AP). ph-httpclient settings (timeouts, proxy) under `peppol.collector.sending.phoss-ap.http.*`; the response timeout must cover a synchronous AS4 send, so the profile sets it to 2 minutes (ph-httpclient: 10 seconds) unless it is configured. The User-Agent is `peppol-reporting-collector/<version>`.
* Each identifier is one path segment, encoded with `URLEncoder` (space as `%20`), as phoss AP's own test sender does.

### Status query

* Supported: `GET <url>/api/outbound/status/{message ID}?includeArchive=true` with the same `X-Token` ([[ADR 0017|ADR-0017-Sending-Profiles]] for when it is called and what it is used for).

| phoss AP answer | `EReportDeliveryStatus` |
|-----------------|-------------------------|
| `sent` | `SENT` (final) |
| `rejected`, `permanently_failed` | `FAILED` (final) |
| `pending`, `sending`, `failed`, `recovering` | `IN_PROGRESS` |
| 404, an unknown value | `UNKNOWN` (raw value: the unknown value; none for 404) |
| 401, 5xx, timeout | query failed, the previous value is kept |

* The raw value (e.g. `permanently_failed`) is stored for the display.

## Alternatives considered

* **Generic configurable HTTP API** (the previous form of this ADR): dropped (Q28, [[ADR 0017|ADR-0017-Sending-Profiles]]).
* **`/submit-sbd` with an SBD built by the collector** (`PeppolSBDHData`, `PeppolSBDHDataWriter`): no advantage with phoss AP; an extension profile for another AP can do it.
* **MLS forwarded by the AP to the collector**: not needed (Q13).
* **phase4 inside the collector**: would make the collector an AP itself (certificate, SMP lookups, retries) - against [[ADR 0001|ADR-0001-Separate-Application]].

## Consequences

* The profile depends on the outbound API of phoss AP, not on its code: HTTP and JSON only.
* The sending phoss AP must be an AP of the reporting service provider, because the report is sent with that SP's AP certificate; its own reporting is switched off.
* Receiver: `9925:be0848934496` on the production network (fixed by the SP Operational Guideline, chapter 6.3); on the test network `9915:helger` by default, as phoss AP does, and configurable with `peppol.collector.receiver` (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q5).
