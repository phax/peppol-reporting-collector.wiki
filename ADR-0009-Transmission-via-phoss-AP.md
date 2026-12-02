# ADR 0009 - Transmission through the outbound API of phoss AP

Status: Proposed (that phoss AP sends the reports is agreed in [peppol-reporting#19](https://github.com/phax/peppol-reporting/discussions/19); the way is proposed here)

## Context

Facts from phoss AP 0.15.0-SNAPSHOT (`OutboundController`, `/api/outbound`, protected by `X-Token` = `phase4.api.requiredtoken`):

* `POST /api/outbound/submit/{senderID}/{receiverID}/{docTypeID}/{processID}/{c1CountryCode}` with the raw XML as body; the AP builds the SBDH. Optional `sbdhInstanceID` query parameter ("A random UUID-based identifier is generated when omitted").
* The submit is synchronous: the transaction is stored, then sent via AS4 in the same request.
  200 = sent, body `Phase4PeppolSendingReport` JSON; 422 = sending failed, the transaction stays and the retry scheduler of the AP takes over; 400 = bad parameters; 401 = token; 404 = sending disabled.
* `GET /api/outbound/status/{sbdhInstanceID}` returns the transaction with `status` (`pending`, `rejected`, `sending`, `sent`, `failed`, `recovering`, `permanently_failed`; final: `sent`, `rejected`, `permanently_failed`) and `mlsStatus`; 404 if unknown.
* `outbound_transaction.sbdh_instance_id` has an index but **no unique constraint**: submitting the same SBDH instance ID twice creates two transactions.
* There is no dedicated "send this TSR/EUSR" endpoint. phoss AP's own reporting sends with sender `0242:<Seat ID without the 3-letter prefix>`, receiver `CPeppolReporting.OPENPEPPOL_PARTICIPANT_ID` (`9925:be0848934496`) in production or `9915:helger` in test, and C1 country `peppol.owner.countrycode`.
* Document type and process are set by `PeppolReportingSupport.sendPeppolReport` (TSR 1.0, EUSR 1.1, process `urn:fdc:peppol.eu:edec:bis:reporting:1.0`).

## Decision

This is the default transmission mode (`peppol.collector.transmission.mode=phossap`); the alternative is the hand-off into a Redis list ([[ADR 0015|ADR-0015-Redis-Report-Hand-off]]).

* The collector implements `IPeppolReportSenderCallback` with ph-httpclient: `POST /api/outbound/submit/...` with the values above, taken from the collector configuration ([[Configuration]]), and the report XML as body.
* The SBDH instance ID is created by the collector (UUID) and stored in `rc_run` with state `SUBMITTING` **before** the call.
* Interpretation of the response:

| phoss AP answer | Callback | Run state |
|-----------------|----------|-----------|
| 200 | returns the body (sending report) | `SUBMITTED` |
| 422 | returns the body; the AP retries itself | `SUBMITTED` |
| 400, 401, 404 | throws | stays `SUBMITTING`, `last_error` set, retry after back-off; alert after N attempts |
| timeout, I/O error, 5xx | throws | stays `SUBMITTING`; next attempt **first** calls `GET /status/{sbdhInstanceID}` |

* Before every repeated submit, the collector asks for the status of the stored SBDH instance ID: 404 → submit again with the same ID; found → `SUBMITTED`. This prevents double reports, because phoss AP does not reject a duplicate SBDH instance ID.
* A worker polls `GET /status/{sbdhInstanceID}` for runs in `SUBMITTED` (default every 10 minutes): `sent` → `DELIVERED`, `rejected` / `permanently_failed` → `FAILED`, otherwise wait. `mlsStatus` is stored for display.
* One phoss AP base URL per deployment (it may be a load balancer in front of an HA phoss AP).

## Alternatives considered

* **`POST /api/outbound/submit-sbd`** with an SBD built by the collector: more control, but duplicates the SBDH logic of phoss AP.
* **New phoss AP endpoint "send report"**: not needed, the generic submit carries everything.
* **phase4 inside the collector**: would make the collector an AP itself (certificate, SMP lookups, retries) - against [[ADR 0001|ADR-0001-Separate-Application]].
* **MLS forwarded by the AP to the collector**: needs new phoss AP code; polling the status (which includes `mlsStatus`) is enough for v1.

## Consequences

* The sending AP must have sending enabled and know the token; its own reporting is switched off.
* Receiver: `9925:be0848934496` on the production network (fixed by the SP Operational Guideline, chapter 6.3); on the test network `9915:helger` by default, as phoss AP does, and configurable with `peppol.collector.receiver` (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q5).
* A unique SBDH instance ID per outbound transaction in phoss AP would make the protocol simpler ([[Upstream Tasks|Upstream-Tasks]] U7, optional).
