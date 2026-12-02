# Data Model

Status: Proposed ([[ADR 0006|ADR-0006-Item-Storage]], [[ADR 0007|ADR-0007-Database-Access]], [[ADR 0008|ADR-0008-Report-Storage]], [[ADR 0010|ADR-0010-Reporting-Runs-and-HA]])

One database, two schemas:

| Schema (proposed) | Owner | Tables | Migration |
|-------------------|-------|--------|-----------|
| `collector` | this project | `rc_source`, `rc_item`, `rc_run` | Flyway, scripts in `db/collector-<dbtype>/` |
| `report` | peppol-reporting-support | `peppol_report`, `peppol_sending_report` | Flyway of peppol-reporting-support (`db/peppol-report-<dbtype>/`), own history table |

Column types below are given for PostgreSQL; the MySQL scripts use the equivalent types.
The UI user data (users, roles, user groups, audit) is stored by ph-oton under `global.datapath`, as in phorm-uploader.

With the Redis channel, Redis only holds data in transit - the lists `peppol:collector:in:<source ID>`, `peppol:collector:rejected:<source ID>` and `peppol:collector:out` ([[ADR 0014|ADR-0014-Redis-Ingestion]], [[ADR 0015|ADR-0015-Redis-Report-Hand-off]]); the database stays the only system of record.

## `rc_source` - the Access Point deployments

| Column | Type | Notes |
|--------|------|-------|
| `source_id` | `varchar(64)` PK | The `sourceid` of the envelope (UUID recommended) |
| `display_name` | `varchar(255)` | Free text for the UI ("phoss AP cluster A") |
| `token_hash` | `varchar(64)` unique | Hex SHA-256 of the token ([[ADR 0005\|ADR-0005-Authentication]]) |
| `enabled` | `boolean` | A disabled source gets 401 |
| `created_dt` | `timestamp(3)` | |
| `last_submission_dt` | `timestamp(3)` NULL | Last accepted envelope; shown in the UI, used for the completeness warning ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) |
| `last_exchange_dt` | `timestamp(3)` NULL | Latest `exchangedt` received |

## `rc_item` - the reporting items

The item columns mirror the table `peppol_reporting_item` of `peppol-reporting-backend-sql`, so that a later move to that backend (if it gets an item key) stays simple.

| Column | Type | Notes |
|--------|------|-------|
| `id` | `bigint` identity PK | Technical key |
| `source_id` | `varchar(64)` | FK `rc_source` |
| `item_id` | `varchar(128)` | `data[].id` of the envelope |
| `received_dt` | `timestamp(3)` | When the collector stored it; needed for late items |
| `exchangedt` | `timestamp(3)` | UTC, from the item |
| `sending` | `boolean` | `true` for direction `send` |
| `c2id`, `c3id` | `varchar(64)` | |
| `dtscheme` / `dtvalue` | `varchar(64)` / `varchar(500)` | |
| `procscheme` / `procvalue` | `varchar(64)` / `varchar(200)` | |
| `tp` | `varchar(64)` | Transport protocol |
| `c1cc`, `c4cc` | `varchar(2)`, `varchar(2)` NULL | |
| `enduserid` | `varchar(256)` | |
| `item_version` | `smallint` | JSON version of the item as received ([[ADR 0012\|ADR-0012-Format-Versions]]) |

Constraints and indexes:

* `UNIQUE (source_id, item_id)` - deduplication across all instances
* index on `exchangedt` - period reads
* index on `received_dt` - late items

## `rc_run` - one row per report

| Column | Type | Notes |
|--------|------|-------|
| `id` | `bigint` identity PK | |
| `period_year`, `period_month` | `smallint` | |
| `report_type` | `varchar(12)` | `EPeppolReportType` ID: `tsr10` or `eusr11` |
| `generation` | `smallint` | 1 for the regular report, 2+ for replacements and retries |
| `state` | `varchar(16)` | `PLANNED`, `CREATED`, `INVALID`, `SUBMITTING`, `SUBMITTED`, `DELIVERED`, `FAILED`, `HANDED_OVER` |
| `transmission_mode` | `varchar(16)` NULL | `phossap` or `redis`, set when the run enters `SUBMITTING` ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]) |
| `hold` | `boolean` | Mode "create only": the worker stops at `CREATED` until an operator releases the run |
| `item_count` | `int` NULL | Items read for the report |
| `items_until_dt` | `timestamp(3)` NULL | Highest `received_dt` included - everything received later is "late" |
| `sbdh_instance_id` | `varchar(64)` NULL | Created before the hand-over; in Redis mode the `messageid` of the pushed element |
| `ap_status`, `ap_mls_status` | `varchar(32)` NULL | Last values of `GET /api/outbound/status/{sbdhInstanceID}` |
| `lease_owner` | `varchar(64)` NULL | Instance ID holding the run |
| `lease_until` | `timestamp(3)` NULL | |
| `attempt_count` | `int` | |
| `next_attempt_dt` | `timestamp(3)` NULL | Back-off for the next try |
| `last_error` | `text` NULL | |
| `created_dt`, `submitted_dt`, `completed_dt` | `timestamp(3)` | |
| `created_by` | `varchar(64)` | `scheduler` or the UI user ID |

Constraint: `UNIQUE (period_year, period_month, report_type, generation)` - creating the runs of a month is idempotent, no matter how many instances try.

The report XML and the sending report are **not** in `rc_run`; they are stored by peppol-reporting-support in the `report` schema.
Linking a run to its stored report needs a read API in peppol-reporting-support ([[Upstream Tasks|Upstream-Tasks]] U3).
