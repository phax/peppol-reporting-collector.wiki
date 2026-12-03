# ADR 0004 - Ingest API: server side of the peppol-reporting envelope

Status: Proposed

## Context

* peppol-reporting 5.0.0 already contains the client side: `peppol-reporting-backend-httpclient` posts a `PeppolReportingEnvelope` (version 1, Seat ID, source ID, 1 to 100 items with item ID) as JSON with an `X-Token` header and expects a `PeppolReportingSubmissionResponse` (accepted, duplicates, rejected).
* The client's behaviour per status code is fixed in `PeppolReportingBackendHttpClient`: 2xx = success (rejected items in the body still raise an exception), 400 with a rejected body = `PeppolReportingSubmissionRejectedException`, 408 / 429 / 5xx / I/O error = retry with exponential back-off and jitter, every other status = error without retry.
* The README of peppol-reporting states: an envelope is accepted or rejected as a whole, and the collector ignores duplicates based on source ID and item ID.
* The discussion agreed on 1:1 submission right after each transaction, optionally batched up to 100 items; no own temporary storage on the AP side.
* There is no OpenAPI description of the protocol yet. phoss AP publishes its own API with springdoc (`springdoc-openapi-starter-webmvc-api` 3.2.1, `OpenApiConfig` with an `X-Token` `@SecurityScheme`, raw spec at `/openapi/v3/api-docs` and `/openapi/v3/api-docs.yaml`, no UI bundled).

## Decision

* The collector implements `POST /api/reporting/items` exactly as described in [[Ingest API|Ingest-API]].
* It reads and writes the JSON **only** through the classes of peppol-reporting (`PeppolReportingEnvelopeJsonHelper`, `PeppolReportingSubmissionResponseJsonHelper`, `PeppolReportingJsonHelper`), never with its own JSON mapping.
* All checks run before the write; one invalid item rejects the whole envelope with HTTP 400 and the list of invalid item IDs with a reason.
* A valid envelope is stored in **one** database transaction; items that exist already count as duplicates, the first version wins and every duplicate is logged as a warning ([[ADR 0006|ADR-0006-Item-Storage]], Q9).
* Items with a document type that is not eligible for reporting are skipped with a warning in the log, not rejected (Q8).
* Status codes are chosen so that the existing client behaves correctly: 503 for temporary problems of the collector (retry), 400 / 401 / 403 / 413 / 415 for problems a retry cannot solve.
* The same envelope can also arrive through a Redis list; that channel shares the checks and the storage code ([[ADR 0014|ADR-0014-Redis-Ingestion]]).
* The collector publishes the OpenAPI description of its ingest API itself, the same way as phoss AP: springdoc in the version of phoss AP, an `OpenApiConfig` with the `X-Token` security scheme, `@Operation` / `@ApiResponses` on the controller documenting every status code and whether the client retries it, spec at `/openapi/v3/api-docs` (JSON) and `.yaml`, without a token and without a bundled UI (owner decision, 2026-12-03: "create it in here as part of the application - like phoss AP"; replaces [[Upstream Tasks|Upstream-Tasks]] U2).

## Alternatives considered

* **Pull** (the collector fetches items from each AP, [phoss-ap#133](https://github.com/phax/phoss-ap/pull/133)): needs an API and reachability on every AP; rejected in the discussion.
* **AS4 with the reporting DTI between APs and collector**: would need a standard format for non-aggregated EUSR data; not available.
* **Own JSON format**: would duplicate the envelope of peppol-reporting.

## Consequences

* An end-to-end test can use the real `PeppolReportingBackendHttpClient` against the collector (phase 3 of the [[Implementation Plan|Implementation-Plan]]).
* The size of one request is bounded (100 items of at most a few hundred bytes each); the request limit is configurable and defaults to 1 MB.
