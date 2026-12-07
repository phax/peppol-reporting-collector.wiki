# Configuration

Status: Proposed ([[ADR 0013|ADR-0013-Configuration]]) - slice 1 reads every key on this page except the sections "Redis" and the MySQL / MongoDB values of "Database", which follow with slice 2 ([[Implementation Plan|Implementation-Plan]]).

All keys are read through ph-config: `application.properties` on the classpath, a system property (`-Dkey=value`) or an environment variable (dots become underscores, upper case, e.g. `PEPPOL_COLLECTOR_SEATID`).
Secrets are only read from configuration and never shown in the UI or written to the log.

## Framework

| Key | Default | Meaning |
|-----|---------|---------|
| `global.debug` | `false` | ph-oton debug mode |
| `global.production` | `false` | ph-oton production mode |
| `global.datapath` | `generated/` (Docker: `/var/peppol-reporting-collector/data/`) | ph-oton data: UI users, roles, audit |
| `server.port` | `8080` | HTTP port (Spring Boot) |
| `springdoc.api-docs.path` | `/openapi/v3/api-docs` | OpenAPI description of the ingest API (also `.yaml`), as phoss AP |
| `webapp.testversion` | `global.debug` | Shows "[TEST]" in the title |

## Administration and security

As phorm-uploader, with the prefix of the collector.

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.admin.initial-password` | none (ph-oton default password) | Password of the predefined administrator, used only when the user is created; secret |
| `peppol.collector.admin.refuse-default-password-in-production` | `true` | With `global.production=true` the start fails while the administrator still has the default password |
| `peppol.collector.security.hsts.enabled` | `false` | Send `Strict-Transport-Security` for HTTPS requests (directly or `X-Forwarded-Proto: https`); only for deployments reachable via HTTPS only |
| `peppol.collector.security.hsts.max-age-seconds` | `31536000` | `max-age` of the HSTS header |
| `peppol.collector.ready.timeout` | `2s` | Time limit of the readiness check `/ready`; a check that takes longer answers "not ready" ([[Operations]]) |

## Service provider

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.seatid` | none, mandatory | Seat ID of the reporting service provider, e.g. `POP000123` ([[ADR 0003\|ADR-0003-One-Seat-ID-per-Deployment]]); at most 64 characters; checked at start (startup check `seat-id`) |
| `peppol.collector.countrycode` | none, mandatory | C1 country code used when sending the reports: the country where the reporting service provider is domiciled (SP Operational Guideline 6.3; phoss AP: `peppol.owner.countrycode`); two upper case letters or digits, checked at start (startup check `sending`) |
| `peppol.collector.network` | `test` | `production` or `test`; selects the default receiver; any other value stops the start |
| `peppol.collector.receiver` | `9925:be0848934496` on production, `9915:helger` on test | Receiver participant of the reports, without scheme (phoss AP uses the same defaults); the test default is the owner decision of Q5 |
| `peppol.collector.instance-id` | host name + random suffix | Lease owner name ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]); at most 64 characters; the default (host name, `-`, 8 random hex digits) is created once per start |

The sender participant is derived from the Seat ID as phoss AP does: `0242:<Seat ID without its 3-letter prefix>` (`SPIDHelper.SPIS_PARTICIPANT_ID_SCHEME` + `APCoreConfig.getPeppolOwnerSPID ()`). The startup check `sending` stops the start if the Seat ID is not a valid Peppol Seat ID (`SPIDHelper.isValidSeatID`), if the receiver is no valid participant ID, or if the country code or the network is invalid.

## Ingestion

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.ingest.http.enabled` | `true` | HTTP ingest API ([[ADR 0004\|ADR-0004-Ingest-API]]); when `false`, `POST /api/reporting/items` answers 404 |
| `peppol.collector.api.max-request-size` | `1MB` | Larger requests are refused with 413; syntax of Spring Boot sizes (`DataSize`), e.g. `512KB`, `2MB` |
| `peppol.collector.ingest.redis.enabled` | `false` | Redis consumer with `BLPOP` ([[ADR 0014\|ADR-0014-Redis-Ingestion]]) |
| `peppol.collector.ingest.redis.timeout` | `5s` | `BLPOP` timeout; also how fast a new source or a shutdown is noticed |
| `peppol.collector.ingest.redis.keys-refresh` | `1m` | How often the key list is re-read from the enabled sources |

## Redis

Needed when the Redis ingestion or the sending profile `redis` is on. Client: Jedis 8.1.0 (the version of peppol-reporting).

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.redis.host` / `.port` | none / `6379` | |
| `peppol.collector.redis.user` / `.password` | none | Redis ACL user of the collector |
| `peppol.collector.redis.ssl` | `false` | TLS to Redis |
| `peppol.collector.redis.database` | `0` | |
| `peppol.collector.redis.key-prefix` | `peppol:collector:` | Prefix of `in:<source ID>`, `rejected:<source ID>`, `out` |

## Database

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.database-type` | none, mandatory | `postgresql`, `mysql` or `mongodb` ([[ADR 0007\|ADR-0007-Database-Access]]); implemented so far: `postgresql`, checked at start by the startup check `database-type` |
| `peppol.collector.jdbc.url` / `.user` / `.password` / `.schema` | none / none / none / `collector` | Connection of the collector tables; the password is a secret |
| `peppol.collector.jdbc.driver` | the driver of the database type (`org.postgresql.Driver`, `com.mysql.cj.jdbc.Driver`) | |
| `peppol.collector.jdbc.*` | ph-db defaults | All other keys of ph-db `JdbcConfigurationConfig` with this prefix: `pooling.*`, `debug.*`, `execution-time-warning.*` |
| `peppol.collector.flyway.enabled` | `true` | Run the migration on start (PostgreSQL / MySQL); scripts in `db/collector-<database type>/` |
| `peppol.collector.flyway.jdbc.url` / `.user` / `.password` | the `peppol.collector.jdbc.*` values | Own connection for the migration, e.g. a user with DDL rights |
| `peppol.collector.flyway.jdbc.schema-create` | `true` | Create the schema if it does not exist |
| `peppol.collector.flyway.history-table` | `flyway_schema_history_collector` | Own history table |
| `peppol.report.jdbc.*`, `peppol.report.flyway.*` | the `peppol.collector.jdbc.*` / `peppol.collector.flyway.*` values, schema `report` | Keys of peppol-reporting-support for the SQL report storage ([[ADR 0008\|ADR-0008-Report-Storage]]); a key set explicitly wins over the derived value |
| `peppol.collector.mongodb.connectionstring` | none, mandatory for `mongodb` | MongoDB connection string; the server must be a replica set |
| `peppol.collector.mongodb.dbname` | `peppol-reporting-collector` | Database of the collector collections and of the report storage |

## Schedule and runs

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.schedule.enabled` | `true` | Create the runs (TSR, EUSR, generation 1) of the previous month automatically. Checked by every instance at the worker interval, independent of `worker.enabled`; from the configured day and time on, missing runs are created until the end of the month, so a time missed while all instances were down is caught up |
| `peppol.collector.schedule.day-of-month` | `3` | 1 to 15 (same range as phoss AP, which defaults to 2); the deadline is the end of day 15 UTC ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]). Like `.hour` and `.minute`, an invalid value is logged as a warning and the default is used |
| `peppol.collector.schedule.hour` / `.minute` | `6` / `7` | 0 to 23 / 0 to 59 |
| `peppol.collector.schedule.time-zone` | `UTC` | Time zone of day and time, e.g. `Europe/Vienna`; an invalid ID is logged and UTC is used |
| `peppol.collector.schedule.hold` | `false` | The runs created by the schedule stop at `CREATED` until an operator releases them |
| `peppol.collector.completeness.max-silence` | `7d` | Before a report is built, warn about every enabled source that has not submitted for this long (or never); the warning is stored on the run and logged. With a notification handler ([[Runtime Extensions\|Runtime-Extensions]]) a source that becomes silent is also notified once, checked at the worker interval |
| `peppol.collector.completeness.block` | `false` | Keep a run in `PLANNED` (checked again every minute, no failed attempt) until every enabled source submitted after the end of the period, or an operator chooses "build anyway" on the run page; from day 11 the wait is logged and shown as an error |
| `peppol.collector.worker.enabled` | `true` | Run the worker loop on this instance; `false` leaves the runs to the other instances |
| `peppol.collector.worker.interval` | `1m` | Pause between two passes of the worker loop; Spring Boot syntax (`30s`, `1m`); the first pass starts one interval after the start |
| `peppol.collector.worker.lease` | `10m` | Lease length, same syntax; while a step runs, the lease is extended every third of it ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]) |
| `peppol.collector.retention.item-months` | `13` | Items of a period are deleted this many months after both reports of the period reached `HANDED_OVER`; `0` disables the deletion ([[ADR 0006\|ADR-0006-Item-Storage]]) |

## Sending

The report is handed over by exactly one sending profile ([[ADR 0017\|ADR-0017-Sending-Profiles]]).

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.sending.profile` | `phoss-ap` | ID of the sending profile: `phoss-ap` ([[ADR 0009\|ADR-0009-Sending-Profile-phoss-AP]]), `redis` (from phase 12, [[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]: `LPUSH` to `<key-prefix>out`) or the ID of an extension ([[ADR 0016\|ADR-0016-Runtime-Extensions]]), e.g. `demo-logging` of the extension demo (only logs, never sends); the start fails if no profile or more than one profile with this ID is on the classpath, or if the profile cannot read its keys |
| `peppol.collector.sending.alert-after` | `5` | Failed hand-over attempts after which a run in `SUBMITTING` is shown as error on the dashboard and the run page, and the notification handlers are told once; at least 1, an invalid value is logged and the default is used |
| `peppol.collector.sending.status-interval` | `15m` | How often the delivery status of a handed-over run is queried, for profiles with a status query; the first query is one interval after the hand-over; Spring Boot syntax |
| `peppol.collector.sending.status-max-age` | `30d` | No further status query this long after the hand-over |
| `peppol.collector.sending.<profile ID>.*` | | Keys of the profile, passed as key prefix to `initFromConfiguration` |

### Profile `phoss-ap`

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.sending.phoss-ap.url` | none, mandatory | Base URL of the phoss AP, e.g. `https://ap.example.org`; `/api/outbound/...` is appended |
| `peppol.collector.sending.phoss-ap.token` | none, mandatory | Value of the `X-Token` header (`phase4.api.requiredtoken` of the AP); secret |
| `peppol.collector.sending.phoss-ap.http.*` | ph-httpclient defaults, but `http.timeout.response` = `2m` | Timeouts, proxy, retries (`HttpClientSettingsConfig.assignConfigValues` with the prefix `peppol.collector.sending.phoss-ap.`, e.g. `peppol.collector.sending.phoss-ap.http.timeout.response=3m`); the response timeout must cover a synchronous AS4 send and stay below the lease; keep the retries of ph-httpclient at 0 (default), the worker repeats a failed hand-over itself |

### Profile `redis`

No own keys: it uses the [Redis](#redis) connection and pushes to `<key-prefix>out`.

## Extensions

| Setting | Default | Meaning |
|---------|---------|---------|
| Environment variable `LOADER_PATH` (or `-Dloader.path`) | Docker image: `/ext` | Directories or jars added to the classpath at start (Spring Boot `PropertiesLauncher`); extensions and extra JDBC drivers go there ([[ADR 0016\|ADR-0016-Runtime-Extensions]]) |
