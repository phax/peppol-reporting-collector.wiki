# ADR 0006 - Items in a collector table with a unique key

Status: Proposed - the owner's task list in [peppol-reporting#19](https://github.com/phax/peppol-reporting/discussions/19) says "persist via the existing reporting backends"; this ADR proposes a deviation, see [[Open Questions|Open-Questions]] Q1.

## Context

* The collector must deduplicate by (source ID, item ID) across all instances, store an envelope atomically, and count the duplicates for the response.
* It needs the receive time of each item to detect late items ([[ADR 0011|ADR-0011-Schedule-and-Late-Items]]).
* The existing backends of peppol-reporting 5.0.0 cannot do this:
  * `IPeppolReportingBackend.storeReportingItem (String sItemID, PeppolReportingItem)` has no source ID and returns nothing (no "was a duplicate" signal).
  * `peppol-reporting-backend-sql` has no item ID column, no primary key and no unique constraint (only an index on `exchangedt`); the README says: "The local backends currently accept the item ID but don't store it."
  * `storeReportingItems` stores item by item; there is no transaction around an envelope.
* For the report creation, the collector only needs `IPeppolReportingItemReader.forEachReportingItem (LocalDate, LocalDate, Consumer)`, which feeds `TSRReportingItemAccumulator` and `EUSRReportingItemAccumulator`.

## Decision

* The collector stores items in its own table `rc_item` ([[Data Model|Data-Model]]) with `UNIQUE (source_id, item_id)`. The item columns use the same names and sizes as `peppol_reporting_item` of the SQL backend.
* An envelope is written in one transaction; per item an insert that skips an existing key and reports 1 (inserted) or 0 (duplicate) affected rows:
  * PostgreSQL: `INSERT ... ON CONFLICT (source_id, item_id) DO NOTHING`.
  * MySQL: `INSERT IGNORE` is **not** used (it turns other errors into warnings too).
    `INSERT ... ON DUPLICATE KEY UPDATE` reports a duplicate as 1 row when the driver sends "found rows", which MySQL Connector/J does by default (`useAffectedRows=false`).
    Proposed: `INSERT ... SELECT ... WHERE NOT EXISTS (...)`; a unique-key violation from a concurrent insert of the same item rolls back the transaction, and the envelope is processed once more.
    The exact statement is verified against both databases in phase 3.
  * duplicates = number of items - inserted.
* The collector implements `IPeppolReportingItemReader` on this table (`exchangedt >= start AND exchangedt < end + 1 day`, streaming), so the report creation is the same code as in phoss AP's `APPeppolReportHelper`.
* No item is ever updated or deleted except by the retention job ([[Open Questions|Open-Questions]] Q6).

## Alternatives considered

* **Extend `peppol-reporting-backend-sql`** with item ID and source ID columns, a unique key and a duplicate signal in `IPeppolReportingBackend`.
  This is the cleaner long-term option, but it changes the SPI of a library used by several AP products, needs a Flyway V2 for five databases, and the source ID does not exist in the SPI.
  It stays possible later because the columns are aligned.
* **Check before insert (`SELECT` then `INSERT`)**: not safe with several instances without the unique key anyway.

## Consequences

* The collector owns its Flyway scripts for the item table.
* The other backends of peppol-reporting (MongoDB, Redis, CSV) are not available to the collector; only SQL databases ([[ADR 0007|ADR-0007-Database-Access]]).
