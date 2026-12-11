# Architecture Overview

## Goal

A service provider that runs several Access Point deployments (different clusters, data centres or AP products, each with its own database) needs **one** TSR and **one** EUSR per month for its Seat ID.
An AP can only report what it has seen itself, and the EUSR cannot be added up from partial reports: the end users must be deduplicated over all APs, so the raw reporting items are needed.

The collector therefore:

1. receives the raw `PeppolReportingItem` objects from every AP through a REST API,
2. stores them deduplicated in its own database,
3. creates, validates and stores the TSR and EUSR once a month, within the Peppol deadline (day 15 of the following month),
4. hands them over for the AS4 transmission to OpenPeppol through a sending profile: to a phoss AP, into a Redis list, or through an extension for another AP; delivery is the job of the AP, whose status the collector shows where the profile can query it.

The collector never reads the database of an AP; every AP pushes its items actively (discussion [peppol-reporting#19](https://github.com/phax/peppol-reporting/discussions/19)).

![System context](images/system-context.png)

## Roles of the participants

| Participant | Responsibility | Component |
|-------------|----------------|-----------|
| Source AP | Creates one reporting item per transaction and submits it immediately; its own report creation and sending is switched off | HTTP: peppol-reporting `peppol-reporting-backend-httpclient` (backend ID `httpclient`), selected with `peppol.reporting.backend=httpclient`; Redis: a Redis list backend ([[Upstream Tasks\|Upstream-Tasks]] U10); in phoss AP also `peppol.reporting.schedule.enabled=false` |
| Redis (optional) | Transport only: per-source ingest lists, rejected lists, out list for reports | [[ADR 0014\|ADR-0014-Redis-Ingestion]], [[ADR 0015\|ADR-0015-Redis-Report-Hand-off]] |
| Report consumer (profile `redis`) | Takes reports from the out list and sends them; no feedback to the collector | outside the collector |
| Collector | Receives, checks and stores items; creates, validates, stores and hands over TSR / EUSR | this project |
| Sending AP | Sends the prepared report via AS4, retries, tracks the transmission | Reached through the sending profile ([[ADR 0017\|ADR-0017-Sending-Profiles]]): phoss AP with `/api/outbound/submit/...` and `/api/outbound/status/...` ([[ADR 0009\|ADR-0009-Sending-Profile-phoss-AP]]), another AP through an extension ([[ADR 0016\|ADR-0016-Runtime-Extensions]]) |
| OpenPeppol | Receives the reports | Participant `9925:be0848934496` (`CPeppolReporting.OPENPEPPOL_PARTICIPANT_ID`) |
| Operator | Manages sources and users, watches runs, triggers replacements | Web UI |

The sending AP may also be one of the source APs; it then submits its own items to the collector like every other source.

## Flows

### Item submission

![Ingest flow](images/ingest-flow.png)

Details: [[Ingest API|Ingest-API]], [[ADR 0004|ADR-0004-Ingest-API]], [[ADR 0006|ADR-0006-Item-Storage]].

### Redis channel (optional)

Items can also arrive through Redis lists (`RPUSH` by the AP, `BLPOP` by the collector), and the reports can be handed off into a Redis list (`LPUSH`, sending profile `redis`) instead of being sent to a phoss AP.

![Redis flows](images/redis-flows.png)

Details: [[ADR 0014|ADR-0014-Redis-Ingestion]], [[ADR 0015|ADR-0015-Redis-Report-Hand-off]].

### Monthly reporting run

![Reporting run](images/reporting-run.png)

![Run states](images/run-states.png)

Details: [[ADR 0017|ADR-0017-Sending-Profiles]], [[ADR 0009|ADR-0009-Sending-Profile-phoss-AP]], [[ADR 0010|ADR-0010-Reporting-Runs-and-HA]], [[ADR 0011|ADR-0011-Schedule-and-Late-Items]].

## Layers

| Layer | Responsibility | Based on |
|-------|----------------|----------|
| Web / UI | Dashboard, runs, sources, items per period, users | ph-oton, ph-oton-bootstrap5 (`-pages`, `-uictrls`, `-stub`) |
| Security | UI users, roles, login; API tokens per source | ph-oton-security; own token check ([[ADR 0005\|ADR-0005-Authentication]]) |
| REST | Ingest API | Spring MVC (`@RestController`, as in phoss AP) |
| Health | `/ping`, `/ready` | ph-oton servlets, identical to phorm-uploader |
| Service | Item validation and deduplication, run scheduler and worker, sending profiles | own code |
| Extensions | SPIs for sending profiles, startup checks, notifications and lifecycle events; jars from `LOADER_PATH` (`/ext`) | `java.util.ServiceLoader`, Spring Boot `PropertiesLauncher`, as phoss AP ([[ADR 0016\|ADR-0016-Runtime-Extensions]]) |
| Reporting | Item model, envelope JSON, TSR / EUSR builders and accumulators, Schematron, marshallers | peppol-reporting 5.0.1 (`peppol-reporting-api`, `peppol-reporting`) |
| Report storage | Validation and storage of created reports, sending reports | peppol-reporting-support 3.0.0 (`PeppolReportingSupport`, `PeppolReportStorageSQL` or `PeppolReportStorageMongoDB`, read access via `IPeppolReportStorageReader`) |
| Persistence | Items, sources, runs | PostgreSQL / MySQL: ph-db (`ph-db-jdbc`), Flyway; MongoDB: `mongodb-driver-sync` ([[ADR 0007\|ADR-0007-Database-Access]]) |
| HTTP client | Sending and status query of the `phoss-ap` profile | ph-httpclient |
| Redis | Ingest consumer (`BLPOP`), sending profile `redis` (`LPUSH`) | Jedis (`RedisClient`) |
| Telemetry (late phase) | Metrics and traces | ph-telemetry with the OpenTelemetry binding, as phoss AP |
| Host | Configuration, lifecycle, scheduling, packaging | Spring Boot, ph-config, Java 21 |

## Stack versions

The versions are aligned with phoss AP 0.15.0-SNAPSHOT and phorm-uploader:

| Component | Version |
|-----------|---------|
| Java | 21 |
| `com.helger:parent-pom` | 3.2.0 |
| Spring Boot | 4.2.0 |
| ph-commons | 12.9.0 |
| ph-web (ph-httpclient) | 11.5.2 |
| ph-db | 8.5.5-SNAPSHOT (the version peppol-ap-support 3.0.0 is built with) |
| ph-oton | 10.9.0 |
| ph-oton-bootstrap5 | 1.0.4 (switch for single stub servlets, `ph-oton.stub.disabled-servlets`) |
| peppol-commons | 13.4.0 |
| peppol-reporting | 5.0.1-SNAPSHOT (in progress; needed for one shared MongoDB client, [[ADR 0007\|ADR-0007-Database-Access]], and the smaller EUSR heap, [[ADR 0008\|ADR-0008-Report-Storage]]) |
| peppol-ap-support (`peppol-reporting-support`) | 3.0.0-SNAPSHOT (in progress, formerly 2.6.0; needed for the reader interface, the result types and reports up to 100 MB and more) |
| springdoc-openapi (`springdoc-openapi-starter-webmvc-api`) | 3.2.1 (as phoss AP) |
| Flyway | 13.13.0 |
| MongoDB Java driver (`mongodb-driver-sync`) | 5.15.0 (as `peppol-reporting-backend-mongodb`) |
| Jedis | 8.1.0 (as `peppol-reporting-backend-redis`) |

Docker image name: `peppol-reporting-collector` (proposed).

## Cross-cutting rules

* **The AP is the source of truth.** The collector only stores what the APs push; it never changes an item.
* **Idempotency everywhere.** Items are unique by (source ID, item ID); runs are unique by (period, report type, generation); every hand-over uses a message ID (the SBDH instance ID with phoss AP) that is stored before the call.
* **No partial batches.** An envelope is stored completely or not at all ([[ADR 0004\|ADR-0004-Ingest-API]]).
* **Every instance is equal.** There is no leader: ingest works on any instance, runs are claimed with a database lease ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]).
* **No invalid report leaves the collector.** A report that fails the Schematron is stored (as peppol-reporting-support does) but never sent.
* **Secrets** (API tokens, the token of the sending profile, database passwords) only via configuration or as hashes in the database; never in the UI after creation, never in the log.
* **Personal data.** End user IDs are stored for the EUSR deduplication only; the UI shows counts, not end user IDs; items are deleted 13 months (configurable) after the reports of their period were handed over ([[ADR 0006|ADR-0006-Item-Storage]]).

![High availability](images/ha-topology.png)

## Code layout

Maven modules as phoss AP ([[ADR 0016|ADR-0016-Runtime-Extensions]]), created in phase 1; groupId `com.helger.peppol`, parent `peppol-reporting-collector-parent-pom`, root package `com.helger.peppol.reportingcollector` (in line with `com.helger.peppol.reportingsupport`):

| Module | Content |
|--------|---------|
| `peppol-reporting-collector-api` | SPI interfaces and their value types, one package per purpose (`...api.sending`, `...api.startup`, `...api.notification`), the build version `CCollectorVersion`; no Spring |
| `peppol-reporting-collector-webapp` | The Spring Boot application (ZIP layout, `PropertiesLauncher`) with the packages below and the built-in profiles |
| `peppol-reporting-collector-extension-demo` | Example extension; not part of a deployment |

Packages of the webapp module:

| Package | Content |
|---------|---------|
| `...config` | `CollectorConfig` (typed access to the ph-config keys), `CApp`, `OpenApiConfig` (springdoc, as phoss AP), `SchedulerConfig` (the worker loop) |
| `...ingest` | `IngestController` (`POST /api/reporting/items`, Spring MVC), `IngestService` (the checks and the storage, shared with the Redis channel later), `ApiExceptionHandler` (plain 405 / 415 instead of the error page of the UI); not `...api`, which is the package of the API module |
| `...run` | `RunWorker` (one pass of the worker loop: claim, step, back-off, then the delivery status queries), `ReportCreator` (TSR / EUSR from the items with the accumulators, validated and stored by `PeppolReportingSupport`), `CollectorItemReader` (`IPeppolReportingItemReader` on `rc_item` with the cut-off), `ReportHandOver` (the `IPeppolReportSenderCallback` adapter between `PeppolReportingSupport.sendPeppolReport` and the sending profile), `RunPlanningHelper` (rules for runs created by an operator, the replacement gate, period end, reminder day and deadline), `MonthlyRunTrigger` (creates the runs of the previous month), `CompletenessHelper` (silent sources, blocked build), `LeaseHeartbeat` (extends the lease while a step runs), `RunWorkerSettings`; trigger and loop are scheduled by `SchedulerConfig` in `...config` |
| `...sending` | `CollectorSendingManager` (the selected and initialised profile), `SendingProfileProviders` (lookup by ID via `ServiceLoader`), `ReportSendingParties` (sender, receiver, C1 country code); `...sending.phossap` with the `phoss-ap` profile |
| `...redis` | Redis client, ingest consumer, `redis` sending profile |
| `...domain` | `CollectorSource`, `CollectorItem`, `CollectorRun`, `ERunState`, `SourceTokenHelper` (token creation and SHA-256 hash) |
| `...db` | Store interfaces (`ISourceManager`, `IItemManager`, `IRunManager`), `CollectorDBManager` (global access in the running application); `...db.jdbc` with Flyway, the PostgreSQL / MySQL statements and the report storage set-up (`CollectorJdbcDatabase`), `...db.mongodb` with the collections and indexes |
| `...ui.pub` / `...ui.secure` | Pages and menu; `PageSecureStart` (dashboard: what needs attention, current and last periods with deadline, delivery status and late items, sources), `PageSecureSources` (sources, tokens, checklist), `PageSecureRuns` (runs with report XML, sending report and delivery status; "create report" including replacements until the deadline, hold / release, "hand over anyway", "build anyway"), `RunUIHelper` (texts and links of runs shared by both pages) |
| `...servlet` | Web app listener and servlet registration, `/ping` and `/ready` ([[ADR 0002\|ADR-0002-Spring-Boot-and-ph-oton]]) |

Coding conventions of the author apply (Hungarian notation, `m_`/`s_` prefixes, space before parentheses, `final` parameters, JSpecify annotations, Apache 2.0 header, ph-commons collections).
