# Data Model

Status: Proposed, the set of stores is decided ([[ADR 0006|ADR-0006-Item-Storage]], [[ADR 0007|ADR-0007-Database-Access]], [[ADR 0008|ADR-0008-Report-Storage]], [[ADR 0010|ADR-0010-Reporting-Runs-and-HA]])

A deployment uses one store: PostgreSQL, MySQL or MongoDB ([[ADR 0007|ADR-0007-Database-Access]]).

| Store | Collector data | Report storage (peppol-reporting-support) | Schema management |
|-------|----------------|--------------------------------------------|-------------------|
| PostgreSQL, MySQL | schema `collector`: tables `rc_source`, `rc_item`, `rc_run` | schema `report`: tables `peppol_report`, `peppol_sending_report` | Flyway, scripts in `db/collector-<dbtype>/`; peppol-reporting-support runs its own Flyway (`db/peppol-report-<dbtype>/`), own history tables |
| MongoDB (replica set) | collections `rc_source`, `rc_item`, `rc_run`, `rc_schema` | collections `peppol-reports`, `peppol-reporting-sending-reports` | Index creation on start, schema version in `rc_schema` |

Column types below are given for PostgreSQL; the MySQL scripts use the equivalent types.
In MongoDB every row is a document with the same field names (`timestamp` → BSON date, `id` → `_id` as `ObjectId`); the constraints become the indexes listed [below](Data-Model#mongodb).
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
| `own_reporting_off_dt`, `own_reporting_off_by` | `timestamp(3)` NULL, `varchar(64)` NULL | When and by whom the operator confirmed that the source creates and sends no reports itself ([[Ingest API\|Ingest-API]], Q23) |
| `silence_notified_dt` | `timestamp(3)` NULL | When the notification handlers were told that the source is silent; reset by the next submission and when a disabled source is enabled ([[ADR 0016\|ADR-0016-Runtime-Extensions]]; Flyway `V3__Notification.sql`) |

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
| `state` | `varchar(16)` | `PLANNED`, `CREATED`, `INVALID`, `SUBMITTING`, `HANDED_OVER`, `FAILED` ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]) |
| `sending_profile` | `varchar(64)` NULL | ID of the sending profile (`phoss-ap`, `redis` or an extension), set when the run enters `SUBMITTING` ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| `hold` | `boolean` | Mode "create only": the worker stops at `CREATED` until an operator releases the run |
| `item_count` | `int` NULL | Items read for the report |
| `items_until_dt` | `timestamp(3)` NULL | Highest `received_dt` included - everything received later is "late" |
| `report_id` | `varchar(255)` NULL | ID of the stored report in peppol-reporting-support (opaque) ([[ADR 0008\|ADR-0008-Report-Storage]]) |
| `sending_report_id` | `varchar(255)` NULL | ID of the stored sending report (opaque) |
| `delivery_status` | `varchar(16)` NULL | `IN_PROGRESS`, `SENT`, `FAILED` or `UNKNOWN` from the status query of the profile; NULL for a profile without status query. Display and replacement gate only ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| `delivery_status_raw` | `varchar(64)` NULL | The AP's own value, e.g. `permanently_failed` |
| `delivery_status_dt` | `timestamp(3)` NULL | Time of the last successful status query |
| `release_confirmed_by` | `varchar(64)` NULL | Operator who confirmed (profile without status query) or forced the hand-over of a replacement |
| `sbdh_instance_id` | `varchar(64)` NULL | Message ID, created before the hand-over: SBDH instance identifier (`phoss-ap`) or `messageid` of the pushed element (`redis`) |
| `lease_owner` | `varchar(64)` NULL | Instance ID holding the run |
| `lease_until` | `timestamp(3)` NULL | |
| `attempt_count` | `int` | |
| `next_attempt_dt` | `timestamp(3)` NULL | Time of the next step: back-off after a failed attempt, the next check of a waiting replacement (`CREATED`), or for `HANDED_OVER` the next delivery status query (`NULL` = no further query) |
| `last_error` | `text` NULL | |
| `created_dt`, `submitted_dt`, `completed_dt` | `timestamp(3)` | `submitted_dt` is the time of the hand-over |
| `created_by` | `varchar(64)` | `scheduler` or the UI user ID |
| `completeness_warning` | `text` NULL | Finding of the completeness check before the build: the silent sources, or why the build waits ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) |
| `completeness_override_by` | `varchar(64)` NULL | Operator who let a waiting run be built anyway |

Constraint: `UNIQUE (period_year, period_month, report_type, generation)` - creating the runs of a month is idempotent, no matter how many instances try.

## MongoDB

| Collection | Unique indexes | Other indexes |
|------------|----------------|---------------|
| `rc_source` | `{source_id: 1}`, `{token_hash: 1}` | - |
| `rc_item` | `{source_id: 1, item_id: 1}` | `{exchangedt: 1}`, `{received_dt: 1}` |
| `rc_run` | `{period_year: 1, period_month: 1, report_type: 1, generation: 1}` | `{state: 1, next_attempt_dt: 1}` for the worker claim |
| `rc_schema` | - | one document with the schema version |

* The duplicate-skipping insert is an `updateOne` with `$setOnInsert` and `upsert` inside a transaction ([[ADR 0006|ADR-0006-Item-Storage]]).
* The lease claim is a `findOneAndUpdate` with the same conditions as the SQL `UPDATE` ([[ADR 0010|ADR-0010-Reporting-Runs-and-HA]]).

## Reports

The report XML and the sending report are **not** in `rc_run`; they are stored by peppol-reporting-support in the `report` schema.
A run is linked to its stored report and sending report through `rc_run.report_id` / `sending_report_id` and `IPeppolReportStorageReader` of peppol-reporting-support 3.0.0 ([[ADR 0008|ADR-0008-Report-Storage]]).
