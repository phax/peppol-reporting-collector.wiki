# Implementation Plan

Phases are ordered by risk; each ends with something runnable.
The plan reuses the verified building blocks of phorm-uploader (Spring Boot + ph-oton wiring, security, `/ping` and `/ready`) and phoss AP (ph-db + Flyway, outbound API as first sending API).

The work is split into slices (owner decision, 2026-12-03, [[Open Questions|Open-Questions]] Q24). Slice 1 is the first releasable version: PostgreSQL, HTTP ingest, HTTP sending. Every later phase adds one store or channel and runs the full test set of slice 1 against it.

### Slice 1 - PostgreSQL, HTTP ingest, HTTP sending

| # | Phase | Result | Exit criterion |
|---|-------|--------|----------------|
| 0 | Wiring Spring Boot + ph-oton ([[ADR 0002\|ADR-0002-Spring-Boot-and-ph-oton]]) | Login page in an executable JAR, wiring copied from phorm-uploader | Acceptance criteria of phorm-uploader ADR 0004 met |
| 1 | Skeleton | Maven project (parent `com.helger:parent-pom` 3.2.0, BOMs of ph-commons, ph-web, ph-db, ph-oton, peppol-commons, peppol-reporting, peppol-ap-support), Java 21, license header check, CI, Dockerfile | `mvn clean install` green on Java 21 |
| 2 | Database | Store interfaces (sources, items, runs) with the JDBC implementation; Flyway for `rc_source`, `rc_item`, `rc_run` on PostgreSQL; peppol-reporting-support storage in schema `report` ([[Data Model\|Data-Model]], [[ADR 0007\|ADR-0007-Database-Access]]) | Schema set up from Docker Compose; duplicate-skipping insert and lease claim tested |
| 3 | Sources and ingest API | Source management (admin) with the source checklist (Q23), token creation / rotation, `POST /api/reporting/items` ([[Ingest API\|Ingest-API]]), OpenAPI description at `/openapi/v3/api-docs` | End-to-end test with the real `PeppolReportingBackendHttpClient`: accept, duplicates (identical and different content, warning logged), skipped ineligible document types, rejection, 401 / 403 / 503 behaviour; parallel duplicate submissions from two threads store one row |
| 4 | Report creation | `IPeppolReportingItemReader` on `rc_item`, TSR / EUSR via the accumulators, validation and storage via `PeppolReportingSupport` with the result type and storage ID (U14); runs `PLANNED` → `CREATED` / `INVALID`; manual "create report" in the UI | Reports for the test files of peppol-reporting equal those of phoss AP for the same items; every failure cause leads to the right state |
| 5 | Transmission | Configurable HTTP `IPeppolReportSenderCallback` (method, URL template, headers, body with or without SBDH, accepted status codes), `SUBMITTING` → `HANDED_OVER`; optional status check as gate for replacements (Q22) ([[ADR 0009\|ADR-0009-Transmission-via-HTTP]]) | Against a phoss AP in the test network with both `submit` and `submit-sbd`: report sent; a crash between "message ID stored" and "AP answered" repeats the request with the same message ID; a replacement waits until the status of the previous generation is final |
| 6 | Scheduler and HA | Monthly trigger, worker loop with leases and lease heartbeat, back-off ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]) | Two instances on one database: each run processed exactly once; killing the lease holder hands the run over; a blocking send longer than the lease keeps its lease |
| 7 | UI (English only, [[Open Questions\|Open-Questions]] Q12) | Dashboard (current and last periods with their deadline, per source last submission and checklist state, silent sources, late items, replacements waiting for the AP), runs with report XML and sending report, replacements until the deadline, hold / release ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) | All operator actions possible without SQL |
| 8 | Hardening + docs | `/ping` and `/ready` (database reachable, migrations done, sending API not part of it), request limits, CSRF / headers review, retention job (items 13 months after the hand-over, [[ADR 0006\|ADR-0006-Item-Storage]]), Docker image, user documentation on this wiki including the source checklist and the sizing guidance (U13) | Security review done; **release of slice 1** |

### Slice 2 - further stores and channels, telemetry

| # | Phase | Result | Exit criterion |
|---|-------|--------|----------------|
| 9 | MySQL | Flyway scripts and the MySQL variant of the duplicate-skipping insert ([[ADR 0006\|ADR-0006-Item-Storage]]) | Test set of slice 1 green on MySQL |
| 10 | MongoDB | MongoDB implementation of the store interfaces, indexes and `rc_schema`, one shared `MongoClient` (peppol-reporting 5.0.1), `PeppolReportStorageMongoDB` ([[ADR 0007\|ADR-0007-Database-Access]]) | Test set of slice 1 green on a single-node replica set |
| 11 | Redis ingestion ([[ADR 0014\|ADR-0014-Redis-Ingestion]]) | `BLPOP` consumer on the keys of the enabled sources, rejected lists, push-back on database errors, UI for rejected entries | Same test set as phase 3 through Redis; two instances never store an envelope twice; database stopped during consumption: no loss except the documented crash window |
| 12 | Redis hand-off ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]) | Transmission mode `redis`: `LPUSH` of the send request, state `HANDED_OVER` | A test consumer with `BRPOP` receives exactly the stored report; crash in `SUBMITTING` repeats the push with the same message ID |
| 13 | Telemetry | ph-telemetry as in phoss AP: a `CollectorMetrics` class with `TelemetryMetrics` counters and histograms (items accepted / duplicate / skipped / rejected per channel, envelope processing time, runs per state, report creation time and item count, hand-over attempts and failures, replacements waiting, Redis backlog), spans for ingest, report creation and hand-over (`Telemetry.withSpan...`), an OpenTelemetry binding module registered via `ServiceLoader`, switched on by configuration | Metrics and traces visible in an OpenTelemetry collector in the test setup; without a binding no overhead beyond the no-op facades |

Upstream dependencies: see [[Upstream Tasks|Upstream-Tasks]]. peppol-ap-support 2.6.0 (U3, U5, U14) is needed from phase 4 on, peppol-reporting 5.0.1 (U12) for phase 10, U10 for real APs in phase 11, U6 for the replay of undelivered items by phoss AP (Q14).

## Later (after v1)

| Topic | Content |
|-------|---------|
| Active notification | Notify operators on `INVALID`, `FAILED`, runs sent late, silent sources, blocked runs from day 11 and late items before the deadline ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]). v1 shows all of these on the dashboard and in the log only; the events are collected in one place in the code so that a notifier interface (e-mail first, other channels as implementations) can be added without touching the worker ([[Open Questions\|Open-Questions]] Q7). |

## Testing

* Unit tests for the ingest checks (every rejection reason, version handling) and for the state machine (every transition, lease conflicts).
* Integration tests against PostgreSQL (slice 1), then MySQL, MongoDB (single-node replica set) and Redis (slice 2), started with Docker Compose (peppol-reporting-support does not accept H2); one test suite, run against every store.
* Deadline tests with a fixed clock: replacement allowed on day 15, refused on day 16; a new generation waits until the previous one is final.
* Contract test with the real client of peppol-reporting, so that a change of the protocol breaks the build.
* A fake sending API (Spring MVC test controller) for the transmission: `POST` and `PUT`, URL placeholders, custom headers, body with and without SBDH, accepted status codes (200, 422 with `2xx,422`), refused codes (400, 401, 500), timeout; status check with final, non-final and 404 answers.
* Report equality: the same item set processed by phoss AP's `APPeppolReportHelper` logic and by the collector gives the same TSR and EUSR.

## Documentation duties

Keep this wiki in sync (Home, Sidebar, ADR list); add "News and noteworthy" to the README once the first version number exists.
