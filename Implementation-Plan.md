# Implementation Plan

Phases are ordered by risk; each ends with something runnable. ✅ marks a finished phase.
The plan reuses the verified building blocks of phorm-uploader (Spring Boot + ph-oton wiring, security, `/ping` and `/ready`) and phoss AP (ph-db + Flyway, runtime extensions, outbound API for the first sending profile).

The work is split into slices (owner decision, 2026-12-03, [[Open Questions|Open-Questions]] Q24). Slice 1 is the first releasable version: PostgreSQL, HTTP ingest, sending profile `phoss-ap`. Every later phase adds one store or channel and runs the full test set of slice 1 against it.

### Slice 1 - PostgreSQL, HTTP ingest, sending to phoss AP

| # | Phase | Result | Exit criterion |
|---|-------|--------|----------------|
| 0 ✅ | Wiring Spring Boot + ph-oton ([[ADR 0002\|ADR-0002-Spring-Boot-and-ph-oton]]) | Login page in an executable JAR, wiring copied from phorm-uploader | Acceptance criteria of phorm-uploader ADR 0004 met |
| 1 ✅ | Skeleton | Maven modules `-api`, `-webapp`, `-extension-demo` ([[ADR 0016\|ADR-0016-Runtime-Extensions]]), ZIP layout with `LOADER_PATH` (parent `com.helger:parent-pom` 3.2.0, BOMs of ph-commons, ph-web, ph-db, ph-oton, ph-oton-bootstrap5, peppol-commons; the BOMs of peppol-reporting and peppol-ap-support follow in phase 4, the first phase that uses them, as `-SNAPSHOT` until released), Java 21, license header check, CI, Dockerfile with `/ext`; startup check SPI `ICollectorStartupCheckSPI` with the demo check, `/ping` as `PingPongServlet` of phorm-uploader; build version `CCollectorVersion` (as `CPhossAPVersion`: Maven-filtered `peppol-reporting-collector-version.properties` in the API module), logged at start and shown on the start page | `mvn clean install` green on Java 21; a jar in `/ext` is on the classpath |
| 2 ✅ | Database | Store interfaces (sources, items, runs) with the JDBC implementation; Flyway for `rc_source`, `rc_item`, `rc_run` on PostgreSQL; peppol-reporting-support storage in schema `report` ([[Data Model\|Data-Model]], [[ADR 0007\|ADR-0007-Database-Access]]); built-in startup check `database-type`; `EReportDeliveryStatus` in the API module; test database `peppol-collector` on `localhost:5432` (locally in the existing PostgreSQL server, otherwise `unittest-db-docker-compose.yml`; CI service), each test class with its own schemas | Schema set up from Docker Compose; duplicate-skipping insert and lease claim tested |
| 3 ✅ | Sources and ingest API | Source management (admin) with the source checklist (Q23), token creation / rotation, `POST /api/reporting/items` ([[Ingest API\|Ingest-API]]), OpenAPI description at `/openapi/v3/api-docs` with `CCollectorVersion` as API version; built-in startup check `seat-id`; the ph-oton stub servlet `PhotonAPIServlet` is switched off, because `/api/*` belongs to the ingest API (ph-oton-bootstrap5 1.0.4) | End-to-end test with the real `PeppolReportingBackendHttpClient`: accept, duplicates (identical and different content, warning logged), skipped ineligible document types, rejection, 401 / 403 / 503 behaviour; parallel duplicate submissions from two threads store one row |
| 4 | Report creation | `IPeppolReportingItemReader` on `rc_item`, TSR / EUSR via the accumulators, validation and storage via `PeppolReportingSupport` with the result type and storage ID (U14); runs `PLANNED` → `CREATED` / `INVALID`; manual "create report" in the UI | Reports for the test files of peppol-reporting equal those of phoss AP for the same items; every failure cause leads to the right state |
| 5 | Sending profiles | Sending profile SPI and selection, callback adapter, `SUBMITTING` → `HANDED_OVER`; profile `phoss-ap` with status query; delivery status job; replacement gate (Q22); a logging profile in the extension demo ([[ADR 0017\|ADR-0017-Sending-Profiles]], [[ADR 0009\|ADR-0009-Sending-Profile-phoss-AP]], [[ADR 0016\|ADR-0016-Runtime-Extensions]]) | Against a phoss AP in the test network: report sent, delivery status `SENT` shown; a crash between "message ID stored" and "AP answered" repeats the request with the same message ID; a replacement waits until the previous generation is final; the demo profile from `/ext` can be selected |
| 6 | Scheduler and HA | Monthly trigger, worker loop with leases and lease heartbeat, back-off ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]) | Two instances on one database: each run processed exactly once; killing the lease holder hands the run over; a blocking send longer than the lease keeps its lease |
| 7 | UI (English only, [[Open Questions\|Open-Questions]] Q12) | Dashboard (current and last periods with their deadline and delivery status, per source last submission and checklist state, silent sources, late items, replacements waiting for the AP), runs with report XML and sending report, replacements until the deadline, hold / release ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) | All operator actions possible without SQL |
| 8 | Hardening + docs | `/ready` as `ReadyServlet` of phorm-uploader (`{"ready":true}`; database reachable, migrations done, sending AP not part of it; `/ping` exists since phase 1), request limits, CSRF / headers review, retention job (items 13 months after the hand-over, [[ADR 0006\|ADR-0006-Item-Storage]]), Docker image, user documentation on this wiki including the source checklist, the sizing guidance (U13) and the page "Runtime Extensions" | Security review done; **release of slice 1** |

### Slice 2 - further stores and channels, telemetry

| # | Phase | Result | Exit criterion |
|---|-------|--------|----------------|
| 9 | MySQL | Flyway scripts and the MySQL variant of the duplicate-skipping insert ([[ADR 0006\|ADR-0006-Item-Storage]]) | Test set of slice 1 green on MySQL |
| 10 | MongoDB | MongoDB implementation of the store interfaces, indexes and `rc_schema`, one shared `MongoClient` (peppol-reporting 5.0.1), `PeppolReportStorageMongoDB` ([[ADR 0007\|ADR-0007-Database-Access]]) | Test set of slice 1 green on a single-node replica set |
| 11 | Redis ingestion ([[ADR 0014\|ADR-0014-Redis-Ingestion]]) | `BLPOP` consumer on the keys of the enabled sources, rejected lists, push-back on database errors, UI for rejected entries | Same test set as phase 3 through Redis; two instances never store an envelope twice; database stopped during consumption: no loss except the documented crash window |
| 12 | Redis hand-off ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]) | Sending profile `redis`: `LPUSH` of the send request, state `HANDED_OVER`, replacements only with operator confirmation | A test consumer with `BRPOP` receives exactly the stored report; crash in `SUBMITTING` repeats the push with the same message ID |
| 13 | Telemetry | ph-telemetry as in phoss AP (instrumentation scope version = `CCollectorVersion`): a `CollectorMetrics` class with `TelemetryMetrics` counters and histograms (items accepted / duplicate / skipped / rejected per channel, envelope processing time, runs per state, report creation time and item count, hand-over attempts and failures, replacements waiting, Redis backlog), spans for ingest, report creation and hand-over (`Telemetry.withSpan...`), an OpenTelemetry binding module registered via `ServiceLoader`, fed through the lifecycle and notification SPIs like `phoss-ap-otel`, switched on by configuration | Metrics and traces visible in an OpenTelemetry collector in the test setup; without a binding no overhead beyond the no-op facades |

Upstream dependencies: see [[Upstream Tasks|Upstream-Tasks]]. peppol-ap-support 3.0.0 (U3, U5, U14, U15, all done, not yet released; formerly 2.6.0) is needed from phase 4 on, peppol-reporting 5.0.1 (U12, U13) from phase 4 on (EUSR heap) and for phase 10, U10 for real APs in phase 11, U6 for the replay of undelivered items by phoss AP (Q14).

## Later (after v1)

| Topic | Content |
|-------|---------|
| Active notification | Notify operators on `INVALID`, `FAILED`, delivery status `FAILED`, runs sent late, silent sources, blocked runs from day 11 and late items before the deadline ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]). v1 shows all of these on the dashboard and in the log and calls the notification SPI ([[ADR 0016\|ADR-0016-Runtime-Extensions]]); an e-mail implementation (other channels as further implementations) follows without touching the worker ([[Open Questions\|Open-Questions]] Q7). |

## Testing

* Unit tests for the ingest checks (every rejection reason, version handling) and for the state machine (every transition, lease conflicts).
* Integration tests against PostgreSQL (slice 1), then MySQL, MongoDB (single-node replica set) and Redis (slice 2), started with Docker Compose (peppol-reporting-support does not accept H2); one test suite, run against every store.
* Deadline tests with a fixed clock: replacement allowed on day 15, refused on day 16; a new generation waits until the previous one is final.
* Contract test with the real client of peppol-reporting, so that a change of the protocol breaks the build.
* A fake phoss AP outbound API (Spring MVC test controller) for the `phoss-ap` profile: 200, 422, 400, 401, 404, 500, timeout; status answers for every `EOutboundStatus` value and 404. A test profile registered through `META-INF/services` in the tests for the SPI selection and the startup failure on an unknown ID.
* Report equality: the same item set processed by phoss AP's `APPeppolReportHelper` logic and by the collector gives the same TSR and EUSR.

## Documentation duties

Keep this wiki in sync (Home, Sidebar, ADR list); add "News and noteworthy" to the README once the first version number exists.
