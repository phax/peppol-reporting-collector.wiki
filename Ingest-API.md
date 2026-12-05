# Ingest API

Status: Proposed ([[ADR 0004|ADR-0004-Ingest-API]]); implemented in phase 3

The collector implements the **server side** of the protocol whose client side is `peppol-reporting-backend-httpclient` (peppol-reporting 5.0.0).
The JSON formats are defined by peppol-reporting (package `com.helger.peppol.reporting.api.envelope`); the collector uses the same classes to read the request and write the response, so both sides cannot drift apart.
The machine-readable description is served by the collector itself at `/openapi/v3/api-docs` (JSON) and `/openapi/v3/api-docs.yaml`, as phoss AP does ([[ADR 0004|ADR-0004-Ingest-API]]).

![Ingest flow](images/ingest-flow.png)

## Endpoint

```
POST /api/reporting/items
X-Token: <token of the source>
Content-Type: application/json
```

The client posts to the complete URL configured in `peppol.reporting.httpclient.url`, so the path is only a convention of the collector.
Proposed AP configuration:

```properties
peppol.reporting.backend=httpclient
peppol.reporting.httpclient.url=https://collector.example.org/api/reporting/items
peppol.reporting.httpclient.token=<token shown once when the source was created>
peppol.reporting.httpclient.seatid=POP000123
peppol.reporting.httpclient.sourceid=5f0c6b1e-0a43-4d5c-9b0e-2c3e5c1f7a10
# phoss AP only: no local report creation and sending
peppol.reporting.schedule.enabled=false
```

### Checklist for every source (mandatory)

OpenPeppol processes only the **latest** report it receives for a period. A source AP that still creates and sends its own TSR / EUSR silently overrides the complete report of the collector whenever it sends later, and the collector cannot detect this (owner decision, 2026-12-03, [[Open Questions|Open-Questions]] Q23).

1. Own report creation and sending switched off (phoss AP: `peppol.reporting.schedule.enabled=false`; other AP products: their equivalent).
2. Reporting backend set to the collector (HTTP or Redis), with Seat ID and source ID.
3. Token stored (HTTP) or Redis ACL user created (Redis).
4. A test transaction shows up in "last submission" of the source.

The source page shows this checklist; the operator confirms point 1 explicitly (`rc_source.own_reporting_off_dt`). The dashboard shows an error for every enabled source without this confirmation.

## Request

`PeppolReportingEnvelope`, serialised by `PeppolReportingEnvelopeJsonHelper`:

```json
{
  "version":1,
  "seatid":"POP000123",
  "sourceid":"5f0c6b1e-0a43-4d5c-9b0e-2c3e5c1f7a10",
  "data":[
    {
      "id":"0e5f3c2a-6f57-4a39-8d21-0c2b6b4f9a77",
      "item":{
        "version":1,
        "exchangedt":"2026-11-04T10:15:30.123Z",
        "direction":"send",
        "c2id":"POP000123",
        "c3id":"POP000456",
        "dtidscheme":"busdox-docid-qns",
        "dtidvalue":"urn:oasis:names:specification:ubl:schema:xsd:Invoice-2::Invoice##urn:cen.eu:en16931:2017#compliant#urn:fdc:peppol.eu:2017:poacc:billing:3.0::2.1",
        "procidscheme":"cenbii-procid-ubl",
        "procidvalue":"urn:fdc:peppol.eu:2017:poacc:billing:01:1.0",
        "transportid":"peppol-transport-as4-v2_0",
        "c1cc":"AT",
        "enduserid":"9915:sender"
      }
    }
  ]
}
```

| Field | Limits (from the source of peppol-reporting 5.0.0) |
|-------|-----------------------------------------------------|
| `version` | must be `1` (envelope), each `item.version` must be `1` |
| `seatid` | 1 to 64 characters (`MAX_LEN_SEAT_ID`) |
| `sourceid` | 1 to 64 characters (`MAX_LEN_SOURCE_ID`) |
| `data` | 1 to 100 entries (`MAX_ITEMS`), item IDs unique within the envelope |
| `data[].id` | 1 to `PeppolReportingItemWithID.MAX_LEN_ITEM_ID` characters (128 in peppol-reporting 5.0.0); the collector uses the constant, never its own number, so the limit follows peppol-reporting (owner decision, 2026-12-03, resolves [[Upstream Tasks\|Upstream-Tasks]] U1); phoss AP uses its transaction ID |
| `data[].item` | complete according to `PeppolReportingItem.Builder.isComplete` (lengths, country codes, `c4cc` only and always for `recv`) |

## Checks

All checks run before anything is written:

1. `X-Token` belongs to an **enabled source** ([[ADR 0005|ADR-0005-Authentication]]).
2. The envelope can be parsed and has version 1.
3. `sourceid` equals the source ID of the token.
4. `seatid` equals the configured Seat ID of the deployment ([[ADR 0003|ADR-0003-One-Seat-ID-per-Deployment]]), case-insensitively as the client compares.
5. For every item:
   * the item can be parsed and is complete,
   * `getReportingServiceProviderID ()` (C2 when sending, C3 when receiving) equals the configured Seat ID.

Items whose document type is not eligible for reporting (`PeppolReportingHelper.isDocumentTypeEligableForReporting (scheme, value)`, the same check the client uses) are **skipped**: not stored, not a reason to reject the envelope, and logged as a warning with source ID, item ID and document type (owner decision, [[Open Questions|Open-Questions]] Q8).
The client already skips them, so this only happens with other clients or after a change of the eligibility rules.

## Responses

| Situation | HTTP status | Body | Client behaviour (peppol-reporting 5.0.0) |
|-----------|-------------|------|------------------------------------------|
| All items stored, already present or skipped | 200 | `{"version":1,"accepted":n,"duplicates":m,"rejected":[]}`; `accepted` counts the stored items only, skipped items are in neither counter | Logs the counts |
| At least one item invalid (check 5) | 400 | `{"version":1,"accepted":0,"duplicates":0,"rejected":[{"id":"...","reason":"..."}]}`, nothing stored | Throws `PeppolReportingSubmissionRejectedException` with the rejected items; no retry |
| Envelope cannot be parsed, wrong version, seat ID mismatch (checks 2, 4) | 400 | `{"error":"..."}` | `PeppolReportingBackendException`, no retry |
| Missing or unknown token, disabled source | 401 | `{"error":"Invalid or missing API token"}` (same text as phoss AP) | No retry |
| `sourceid` not the one of the token (check 3) | 403 | `{"error":"..."}` | No retry |
| Not JSON | 415 | - | No retry |
| Other method than `POST` | 405 with `Allow: POST` | - | - |
| HTTP ingest switched off (`peppol.collector.ingest.http.enabled=false`) | 404 | - | No retry |
| Request larger than the configured limit | 413 | - | No retry |
| Database not available, instance shutting down | 503 | - | Retry with back-off |

The rejected items carry the reason in English. For an incomplete item the reason is generic for now ("The reporting item is incomplete or has an invalid field"), because `PeppolReportingJsonHelper.toDomain` only logs the cause ([[Upstream Tasks\|Upstream-Tasks]] U16).
A rejection is never partial: `accepted` and `duplicates` are `0` whenever `rejected` is not empty (enforced by `PeppolReportingSubmissionResponse`).

## Redis channel

Status: owner decision for `BLPOP`, details proposed ([[ADR 0014|ADR-0014-Redis-Ingestion]])

The same envelope can be delivered through Redis instead of HTTP:

| Aspect | HTTP | Redis |
|--------|------|-------|
| Transport | `POST /api/reporting/items` | AP: `RPUSH peppol:collector:in:<source ID> <envelope JSON>`; collector: `BLPOP` |
| Authentication | `X-Token` per source | Redis ACL user per source, allowed to push only to its own key |
| Source binding | token → source; `sourceid` must match | key → source; `sourceid` must match |
| Checks, storage, duplicates | as above | identical code |
| Rejection | 400 response to the AP | entry in `peppol:collector:rejected:<source ID>` (original + response), shown in the UI; the AP is not informed |
| Collector unavailable | 503, client retries | element stays in Redis until a collector pops it; database down after the pop: pushed back to the head |
| Loss window | none (the AP gets no 2xx before the commit) | crash between `BLPOP` and commit loses the envelope (accepted and documented, [[Open Questions\|Open-Questions]] Q16) |
| AP component | `peppol-reporting-backend-httpclient` (exists) | Redis list backend ([[Upstream Tasks\|Upstream-Tasks]] U10, new) |

![Redis flows](images/redis-flows.png)

The existing `peppol-reporting-backend-redis` is a storage backend (hashes plus per-day lists, no item ID, no source ID, nothing removed) and is **not** used for this channel.

## Duplicates

The unique key is (source ID, item ID).
Re-sending an item - after a timeout, a 5xx, or a restart of the AP - is always safe: it is counted as a duplicate.
The **first version wins**; the stored item is never changed (owner decision, [[Open Questions|Open-Questions]] Q9).
Every duplicate is logged as a warning with source ID and item ID, after the commit. For that the collector reads the stored item and compares it field by field; the warning says whether the content is identical (a normal retry of the AP) or different (the differing fields are named, not their values, because of the end user ID).
