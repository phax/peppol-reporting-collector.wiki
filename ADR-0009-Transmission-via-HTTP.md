# ADR 0009 - Transmission through a configurable HTTP API

Status: Accepted (owner decisions, 2026-12-02, [[Open Questions|Open-Questions]] Q13: "No polling needed - job of the AP"; Q18: "the collector should work without it [phoss AP] as well; therefore the 'sending API' must also be configurable (POST or PUT, URL, custom headers, with or without SBDH)"); the details below are proposed

## Context

* The collector is not an AP: an AP sends the reports via AS4 ([[ADR 0001|ADR-0001-Separate-Application]]). phoss AP is the obvious one, but the collector must also work with other APs.
* Facts from phoss AP 0.15.0-SNAPSHOT (`OutboundController`, `/api/outbound`, protected by `X-Token` = `phase4.api.requiredtoken`), as the main example:
  * `POST /api/outbound/submit/{senderID}/{receiverID}/{docTypeID}/{processID}/{c1CountryCode}` with the raw XML as body; the AP builds the SBDH. Optional `sbdhInstanceID` query parameter ("A random UUID-based identifier is generated when omitted").
  * `POST /api/outbound/submit-sbd` with a complete SBD as body; "All Peppol metadata (sender, receiver, document type, process, C1 country code) and the MLS_TYPE are extracted from the SBDH."
  * Both are synchronous: the transaction is stored, then sent via AS4 in the same request.
    200 = sent, body `Phase4PeppolSendingReport` JSON; 422 = sending failed, the transaction stays and the retry scheduler of the AP takes over; 400 = bad parameters; 401 = token; 404 = sending disabled.
  * `outbound_transaction.sbdh_instance_id` has an index but **no unique constraint**: submitting the same SBDH instance ID twice creates two transactions.
* phoss AP's own reporting sends with sender `0242:<Seat ID without the 3-letter prefix>`, receiver `CPeppolReporting.OPENPEPPOL_PARTICIPANT_ID` (`9925:be0848934496`) in production or `9915:helger` in test, and C1 country `peppol.owner.countrycode`.
* Document type and process are set by `PeppolReportingSupport.sendPeppolReport` (TSR 1.0, EUSR 1.1, process `urn:fdc:peppol.eu:edec:bis:reporting:1.0`) and passed to the `IPeppolReportSenderCallback`.
* peppol-commons `peppol-sbdh` builds an SBD: `PeppolSBDHData` (sender, receiver, document type, process, C1 country, instance identifier, business message) and `PeppolSBDHDataWriter`.
* Per the TSR / EUSR specification, section 2.2.3, OpenPeppol processes only the latest report received for a period.

## Decision

Transmission mode `peppol.collector.transmission.mode=http` (default); the alternative is the hand-off into a Redis list ([[ADR 0015|ADR-0015-Redis-Report-Hand-off]]).

### Request

The `IPeppolReportSenderCallback` sends one HTTP request with ph-httpclient, built from configuration ([[Configuration]]):

| Part | Configuration | Notes |
|------|---------------|-------|
| Method | `peppol.collector.http.method` = `POST` (default) or `PUT` | |
| URL | `peppol.collector.http.url`, a template | Placeholders `{senderid}`, `{receiverid}`, `{doctypeid}`, `{processid}`, `{c1cc}`, `{messageid}`, `{reporttype}`, `{period}`, `{generation}`; each value is URL-encoded before it is inserted. Identifiers are in URI-encoded form (`iso6523-actorid-upis::0242:...`) |
| Headers | `peppol.collector.http.header.<name>` = value, any number | e.g. `X-Token` or `Authorization`; values are secrets and never logged |
| Body | `peppol.collector.http.sbdh` = `false` (default) or `true` | `false`: the report XML. `true`: an SBD built with `PeppolSBDHData` / `PeppolSBDHDataWriter`, with the message ID as SBDH instance identifier. `Content-Type: application/xml` in both cases unless a header overrides it |
| Accepted status codes | `peppol.collector.http.accepted-status` = `2xx` (default) | Comma-separated codes or classes, e.g. `2xx,422` for phoss AP, where 422 means "the AP retries itself" |

* The **message ID** (UUID) is created by the collector and stored in `rc_run.sbdh_instance_id` with state `SUBMITTING` **before** the request; a repeated request uses the same ID.
* Examples for phoss AP:

```properties
# phoss AP builds the SBDH
peppol.collector.http.url=https://ap.example.org/api/outbound/submit/{senderid}/{receiverid}/{doctypeid}/{processid}/{c1cc}?sbdhInstanceID={messageid}
peppol.collector.http.header.X-Token=...
peppol.collector.http.accepted-status=2xx,422

# the collector builds the SBDH
peppol.collector.http.url=https://ap.example.org/api/outbound/submit-sbd
peppol.collector.http.sbdh=true
peppol.collector.http.header.X-Token=...
peppol.collector.http.accepted-status=2xx,422
```

### Response

| Answer | Callback | Run state |
|--------|----------|-----------|
| Accepted status code | returns status code and body; peppol-reporting-support stores them as sending report ([[ADR 0008\|ADR-0008-Report-Storage]]) | `HANDED_OVER` (final) |
| Other status code | throws | stays `SUBMITTING`, `last_error` with status code and the start of the body; retry after back-off; shown as error on the dashboard after `peppol.collector.http.alert-after` attempts |
| Timeout, I/O error | throws | as above; the next attempt sends again with the same message ID |

* **No status polling and no MLS feedback** (Q13): once the AP accepted the report, delivering it is the job of the AP, including its retries. The collector's view ends at `HANDED_OVER`, the same final state as in Redis mode.
* A repeated request after an unclear outcome (timeout, crash in `SUBMITTING`) can make the AP send the same report twice. This is accepted: both transmissions carry the identical report, and OpenPeppol processes only the latest. An AP that deduplicates by SBDH instance ID avoids it ([[Upstream Tasks|Upstream-Tasks]] U7).
* One endpoint per deployment (it may be a load balancer in front of an HA AP). ph-httpclient settings (timeouts, proxy) under `peppol.collector.http.*`; the read timeout must cover a synchronous AS4 send.

### Optional status check: gate for replacements

Status: Accepted (owner decision, 2026-12-03, [[Open Questions|Open-Questions]] Q22)

Without delivery feedback (Q13) an AP that still retries an older generation can deliver it after a newer replacement, and OpenPeppol would process the older one. To prevent this, a status check can be configured. It is **not** delivery tracking: it is only used to decide when a replacement may be handed over.

| Part | Configuration | Notes |
|------|---------------|-------|
| URL | `peppol.collector.http.status.url`, a template | Same placeholders as the sending URL; `{messageid}` is the message ID of the previous generation. Not set = no status check |
| Headers | `peppol.collector.http.status.header.<name>` | Defaults to the headers of the sending API |
| Field | `peppol.collector.http.status.json-pointer` | JSON pointer to the status value in the response, e.g. `/status` |
| Final values | `peppol.collector.http.status.final-values` | Comma-separated, e.g. `sent,rejected,permanently_failed` |

* A replacement (generation 2, 3, ...) in `CREATED` is handed over only when the status of the previous generation is one of the final values. Until then the worker checks again in every loop; the dashboard shows "waiting for the AP to finish generation N".
* A 404 or another error keeps the replacement waiting and is shown on the dashboard; an operator can release it explicitly ("hand over anyway").
* Without a configured status check, the UI warns when a replacement is created and the operator must confirm that the AP has finished the previous generation.
* The deadline rule of [[ADR 0011|ADR-0011-Schedule-and-Late-Items]] applies: a replacement still waiting at the deadline becomes `FAILED`.
* Example for phoss AP (`GET /api/outbound/status/{sbdhInstanceID}` returns an `OutboundTransactionResponse` JSON with the field `status`, values of `EOutboundStatus`):

```properties
peppol.collector.http.status.url=https://ap.example.org/api/outbound/status/{messageid}?includeArchive=true
peppol.collector.http.status.json-pointer=/status
peppol.collector.http.status.final-values=sent,rejected,permanently_failed
```

## Alternatives considered

* **Fixed phoss AP client** with status polling (`GET /api/outbound/status/{sbdhInstanceID}`, states `SUBMITTED` / `DELIVERED`): the previous proposal; replaced, because the collector must work without phoss AP (Q18) and delivery tracking is the job of the AP (Q13).
* **MLS forwarded by the AP to the collector**: not needed (Q13).
* **New phoss AP endpoint "send report"**: not needed, the generic submit endpoints carry everything.
* **phase4 inside the collector**: would make the collector an AP itself (certificate, SMP lookups, retries) - against [[ADR 0001|ADR-0001-Separate-Application]].

## Consequences

* Any AP or bridge with an HTTP API can send the reports; the collector has no compile or protocol dependency on phoss AP.
* The sending AP must be an AP of the reporting service provider, because the report is sent with that SP's AP certificate; its own reporting is switched off.
* The dashboard shows `HANDED_OVER`, not "delivered"; failed AS4 deliveries are visible in the AP only.
* The rule "a new generation only after the previous one is final" ([[ADR 0011|ADR-0011-Schedule-and-Late-Items]]) orders the hand-overs; the optional status check above also makes sure that the AP has finished the older generation. Without it, the operator confirms this.
* Receiver: `9925:be0848934496` on the production network (fixed by the SP Operational Guideline, chapter 6.3); on the test network `9915:helger` by default, as phoss AP does, and configurable with `peppol.collector.receiver` (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q5).
