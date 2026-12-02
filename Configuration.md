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

## Service provider

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.seatid` | none, mandatory | Seat ID of the reporting service provider, e.g. `POP000123` ([[ADR 0003\|ADR-0003-One-Seat-ID-per-Deployment]]) |
| `peppol.collector.countrycode` | none, mandatory | C1 country code used when sending the reports (phoss AP: `peppol.owner.countrycode`) |
| `peppol.collector.network` | `test` | `production` or `test`; selects the default receiver |
| `peppol.collector.receiver` | `9925:be0848934496` on production, `9915:helger` on test | Receiver participant of the reports (phoss AP uses the same defaults) |
| `peppol.collector.instance-id` | host name + random suffix | Lease owner name ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]) |

The sender participant is derived from the Seat ID as phoss AP does: `0242:<Seat ID without its 3-letter prefix>` (`SPIDHelper.SPIS_PARTICIPANT_ID_SCHEME` + `APCoreConfig.getPeppolOwnerSPID ()`).

## Ingest API

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.api.max-request-size` | `1 MB` | Larger requests are refused with 413 |

## Database

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.jdbc.database-type` | none | `postgresql` or `mysql` |
| `peppol.collector.jdbc.url` / `.user` / `.password` / `.schema` | none / none / none / `collector` | Connection of the collector tables |
| `peppol.collector.flyway.enabled` | `true` | Run the migration on start |
| `peppol.collector.flyway.history-table` | `flyway_schema_history_collector` | Own history table |
| `peppol.report.jdbc.*`, `peppol.report.flyway.*` | the `peppol.collector.jdbc.*` connection, schema `report` | Keys of peppol-reporting-support for the report storage ([[ADR 0008\|ADR-0008-Report-Storage]]) |

## Schedule and runs

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.schedule.enabled` | `true` | Create the runs of the previous month automatically |
| `peppol.collector.schedule.day-of-month` | `2` | 1 to 15 (same range as phoss AP) |
| `peppol.collector.schedule.hour` / `.minute` | `6` / `7` | |
| `peppol.collector.schedule.time-zone` | `UTC` | |
| `peppol.collector.schedule.hold` | `false` | Stop at `CREATED` until an operator releases the run |
| `peppol.collector.completeness.max-silence` | `7d` | Warn if an enabled source has not submitted for this long |
| `peppol.collector.completeness.block` | `false` | Keep runs in `PLANNED` while a source is silent |
| `peppol.collector.worker.interval` | `1m` | Worker loop |
| `peppol.collector.worker.lease` | `10m` | Lease length |
| `peppol.collector.status.interval` | `10m` | Status polling of submitted runs |

## phoss AP

| Key | Default | Meaning |
|-----|---------|---------|
| `peppol.collector.phossap.url` | none, mandatory | Base URL of the sending phoss AP |
| `peppol.collector.phossap.token` | none | `X-Token` (phoss AP `phase4.api.requiredtoken`) |
| `peppol.collector.phossap.*` | ph-httpclient defaults | Timeouts, proxy (`HttpClientSettingsConfig` with this prefix); the read timeout must cover the synchronous AS4 send |
