# ADR 0006 - Items in a collector table / collection with a unique key

Status: Accepted (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q1: "separate table layout - postgres and mysql and mongodb")

## Context

* The collector must deduplicate by (source ID, item ID) across all instances, store an envelope atomically, and count the duplicates for the response.
* It needs the receive time of each item to detect late items ([[ADR 0011|ADR-0011-Schedule-and-Late-Items]]).
* The existing backends of peppol-reporting 5.0.0 cannot do this:
  * `IPeppolReportingBackend.storeReportingItem (String sItemID, PeppolReportingItem)` has no source ID and returns nothing (no "was a duplicate" signal).
  * `peppol-reporting-backend-sql` has no item ID column, no primary key and no unique constraint (only an index on `exchangedt`); the README says: "The local backends currently accept the item ID but don't store it."
  * `peppol-reporting-backend-mongodb` writes one document per item, also without the item ID.
  * `storeReportingItems` stores item by item; there is no transaction around an envelope.
* For the report creation, the collector only needs `IPeppolReportingItemReader.forEachReportingItem (LocalDate, LocalDate, Consumer)`, which feeds `TSRReportingItemAccumulator` and `EUSRReportingItemAccumulator`.

## Decision

* The collector uses its **own layout**, not the reporting backends: table / collection `rc_item` ([[Data Model|Data-Model]]) with a unique key on (source ID, item ID). The item fields use the same names and sizes as `peppol_reporting_item` of the SQL backend.
* Supported stores: **PostgreSQL**, **MySQL** and **MongoDB** ([[ADR 0007|ADR-0007-Database-Access]]). A deployment uses exactly one of them.
* An envelope is written in one transaction; per item an insert that skips an existing key and tells whether it inserted:
  * PostgreSQL: `INSERT ... ON CONFLICT (source_id, item_id) DO NOTHING`, 1 or 0 affected rows.
  * MySQL: `INSERT IGNORE` is **not** used (it turns other errors into warnings too).
    `INSERT ... ON DUPLICATE KEY UPDATE` reports a duplicate as 1 row when the driver sends "found rows", which MySQL Connector/J does by default (`useAffectedRows=false`).
    Proposed: `INSERT ... SELECT ... WHERE NOT EXISTS (...)`; a unique-key violation from a concurrent insert of the same item rolls back the transaction, and the envelope is processed once more.
  * MongoDB: unique index `{source_id: 1, item_id: 1}`; per item `updateOne` with a filter on `source_id` and `item_id`, `$setOnInsert` with the item fields and `upsert = true`, inside a multi-document transaction (`ClientSession.withTransaction`). An upserted ID in the `UpdateResult` means "inserted", none means "duplicate". A write conflict with a concurrent transaction aborts the transaction, and the envelope is processed once more.
  * The exact statements are verified against all three stores in phase 2 / 3.
  * duplicates = number of items - inserted.
* The collector implements `IPeppolReportingItemReader` per store (`exchangedt >= start AND exchangedt < end + 1 day`, streaming cursor), so the report creation is the same code as in phoss AP's `APPeppolReportHelper`.
* No item is ever updated or deleted except by the retention job: items of a period are deleted `peppol.collector.retention.item-months` (default 13) months after both reports of the period reached `HANDED_OVER`; a period whose reports never got there keeps its items (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q6). Reports and sending reports are never deleted.
  Implemented in phase 8 (`ItemRetention`): the job runs every hour on every instance; the start of the retention time is the latest hand-over of the period; a period with a generation still in `PLANNED`, `CREATED` or `SUBMITTING` keeps its items; a refused replacement (`FAILED`) does not keep them.

## Alternatives considered

* **Extend `peppol-reporting-backend-sql` / `-mongodb`** with item ID and source ID, a unique key and a duplicate signal in `IPeppolReportingBackend`: changes the SPI of a library used by several AP products, and the source ID does not exist in the SPI. Not chosen by the owner (Q1).
* **Check before insert (`SELECT` then `INSERT`)**: not safe with several instances without the unique key anyway.
* **MongoDB `insertMany` with `ordered = false`**, counting the duplicate-key errors: an error inside a transaction aborts it, so the envelope would not be all or nothing.

## Consequences

* The collector owns its schema: Flyway scripts for PostgreSQL and MySQL, index creation for MongoDB ([[ADR 0007|ADR-0007-Database-Access]]).
* Item, source and run access sit behind interfaces with a JDBC and a MongoDB implementation; one test suite runs against all three stores.
* MongoDB must run as a **replica set** (a single-node replica set is enough), because multi-document transactions are not available on a standalone server.
