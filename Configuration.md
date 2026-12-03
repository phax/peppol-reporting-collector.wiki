# Configuration

Status: Proposed ([[ADR 0013|ADR-0013-Configuration]]) - the keys are a design, not yet implemented.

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

## Service provider

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.seatid` | none, mandatory | Seat ID of the reporting service provider, e.g. `POP000123` ([[ADR 0003\|ADR-0003-One-Seat-ID-per-Deployment]]) |
| `peppol.collector.countrycode` | none, mandatory | C1 country code used when sending the reports: the country where the reporting service provider is domiciled (SP Operational Guideline 6.3; phoss AP: `peppol.owner.countrycode`) |
| `peppol.collector.network` | `test` | `production` or `test`; selects the default receiver |
| `peppol.collector.receiver` | `9925:be0848934496` on production, `9915:helger` on test | Receiver participant of the reports (phoss AP uses the same defaults); the test default is the owner decision of Q5 |
| `peppol.collector.instance-id` | host name + random suffix | Lease owner name ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]) |

The sender participant is derived from the Seat ID as phoss AP does: `0242:<Seat ID without its 3-letter prefix>` (`SPIDHelper.SPIS_PARTICIPANT_ID_SCHEME` + `APCoreConfig.getPeppolOwnerSPID ()`).

## Ingestion

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.ingest.http.enabled` | `true` | HTTP ingest API ([[ADR 0004\|ADR-0004-Ingest-API]]) |
| `peppol.collector.api.max-request-size` | `1 MB` | Larger requests are refused with 413 |
| `peppol.collector.ingest.redis.enabled` | `false` | Redis consumer with `BLPOP` ([[ADR 0014\|ADR-0014-Redis-Ingestion]]) |
| `peppol.collector.ingest.redis.timeout` | `5s` | `BLPOP` timeout; also how fast a new source or a shutdown is noticed |
| `peppol.collector.ingest.redis.keys-refresh` | `1m` | How often the key list is re-read from the enabled sources |

## Redis

Needed when the Redis ingestion or the Redis transmission mode is on. Client: Jedis 8.1.0 (the version of peppol-reporting).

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
| `peppol.collector.database-type` | none, mandatory | `postgresql`, `mysql` or `mongodb` ([[ADR 0007\|ADR-0007-Database-Access]]) |
| `peppol.collector.jdbc.url` / `.user` / `.password` / `.schema` | none / none / none / `collector` | Connection of the collector tables |
| `peppol.collector.flyway.enabled` | `true` | Run the migration on start (PostgreSQL / MySQL) |
| `peppol.collector.flyway.history-table` | `flyway_schema_history_collector` | Own history table |
| `peppol.report.jdbc.*`, `peppol.report.flyway.*` | the `peppol.collector.jdbc.*` connection, schema `report` | Keys of peppol-reporting-support for the SQL report storage ([[ADR 0008\|ADR-0008-Report-Storage]]) |
| `peppol.collector.mongodb.connectionstring` | none, mandatory for `mongodb` | MongoDB connection string; the server must be a replica set |
| `peppol.collector.mongodb.dbname` | `peppol-reporting-collector` | Database of the collector collections and of the report storage |

## Schedule and runs

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.schedule.enabled` | `true` | Create the runs of the previous month automatically |
| `peppol.collector.schedule.day-of-month` | `3` | 1 to 15 (same range as phoss AP, which defaults to 2); the deadline is the end of day 15 UTC ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) |
| `peppol.collector.schedule.hour` / `.minute` | `6` / `7` | |
| `peppol.collector.schedule.time-zone` | `UTC` | |
| `peppol.collector.schedule.hold` | `false` | Stop at `CREATED` until an operator releases the run |
| `peppol.collector.completeness.max-silence` | `7d` | Warn if an enabled source has not submitted for this long |
| `peppol.collector.completeness.block` | `false` | Keep runs in `PLANNED` while a source is silent |
| `peppol.collector.worker.interval` | `1m` | Worker loop |
| `peppol.collector.worker.lease` | `10m` | Lease length |
| `peppol.collector.retention.item-months` | `13` | Items of a period are deleted this many months after both reports of the period reached `HANDED_OVER`; `0` disables the deletion ([[ADR 0006\|ADR-0006-Item-Storage]]) |

## Transmission

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.transmission.mode` | `http` | `http` ([[ADR 0009\|ADR-0009-Transmission-via-HTTP]]: request to a configurable sending API) or `redis` ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]: `LPUSH` to `<key-prefix>out`); no feedback in either mode |

## Sending API

Needed for the transmission mode `http` (owner decision, [[Open Questions\|Open-Questions]] Q18). Examples for phoss AP are in [[ADR 0009\|ADR-0009-Transmission-via-HTTP]].

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.http.method` | `POST` | `POST` or `PUT` |
| `peppol.collector.http.url` | none, mandatory in mode `http` | URL template; placeholders `{senderid}`, `{receiverid}`, `{doctypeid}`, `{processid}`, `{c1cc}`, `{messageid}`, `{reporttype}`, `{period}`, `{generation}`, each URL-encoded |
| `peppol.collector.http.header.<name>` | none | Any number of request headers, e.g. `peppol.collector.http.header.X-Token`; values are secrets |
| `peppol.collector.http.sbdh` | `false` | `false`: body is the report XML; `true`: body is an SBD built by the collector, with the message ID as SBDH instance identifier |
| `peppol.collector.http.accepted-status` | `2xx` | Status codes that mean "handed over", comma-separated codes or classes (phoss AP: `2xx,422`) |
| `peppol.collector.http.status.url` | none | Optional status check, URL template; gates replacements only ([[ADR 0009\|ADR-0009-Transmission-via-HTTP]], Q22) |
| `peppol.collector.http.status.header.<name>` | the headers of the sending API | Headers of the status request |
| `peppol.collector.http.status.json-pointer` | `/status` | Where the status is in the JSON response |
| `peppol.collector.http.status.final-values` | none, mandatory with a status URL | Comma-separated final status values (phoss AP: `sent,rejected,permanently_failed`) |
| `peppol.collector.http.alert-after` | `5` | Failed attempts after which a run in `SUBMITTING` is shown as error |
| `peppol.collector.http.*` | ph-httpclient defaults | Timeouts, proxy (`HttpClientSettingsConfig` with this prefix); the read timeout must cover a synchronous AS4 send |
