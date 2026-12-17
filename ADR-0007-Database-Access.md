# ADR 0007 - PostgreSQL and MySQL with ph-db and Flyway, MongoDB with the sync driver

Status: Accepted for the set of databases (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q1); libraries and migration approach proposed

## Context

* phoss AP uses `ph-db-jdbc` and `ph-db-flyway` with Flyway 13.13.0, no JPA and no Spring Data; PostgreSQL is the default, MySQL is supported, H2 is used for tests, DB2 is experimental.
* peppol-reporting-support stores reports
  * with ph-db (`PeppolReportSQLHandler`, `PeppolReportStorageSQL`) and its own Flyway migration; it accepts MySQL, PostgreSQL, SQL Server, DB2 and Oracle, **not** H2;
  * or in MongoDB (`PeppolReportStorageMongoDB` with `PeppolReportMongoDBHandler`), collections `peppol-reports` and `peppol-reporting-sending-reports`.
* peppol-reporting's `peppol-reporting-backend-mongodb` uses `org.mongodb:mongodb-driver-sync` 5.15.0 through its `MongoClientWrapper`. Up to 5.0.0 it only offered `getCollection` and `isDBWritable`, without access to the `MongoClient` and therefore without sessions or transactions. Since 5.0.1 ([peppol-reporting#27](https://github.com/phax/peppol-reporting/issues/27)) it also has `getMongoClient ()` / `getDatabase ()` and a constructor `MongoClientWrapper (MongoClient, String sDBName)` for an existing client, which `close ()` does not close; `isDBWritable ()` then checks `getClusterDescription ().hasWritableServer ()`.
* Atomic claims in phoss AP are conditional `UPDATE ... WHERE ...` statements and `SELECT ... FOR UPDATE SKIP LOCKED`.

## Decision

* Supported stores in v1: **PostgreSQL**, **MySQL** and **MongoDB**, selected with `peppol.collector.database-type` ([[Configuration]]). The collector data and the report storage are always in the same store.
* **PostgreSQL / MySQL**
  * Access with ph-db (`DBExecutor`, `performInTransaction`), the same library family as phoss AP and peppol-reporting-support; no JPA, no Spring Data, no Spring `JdbcTemplate`.
  * Schema migration with Flyway via `ph-db-flyway`, scripts per database type in `db/collector-<dbtype>/`, own history table.
  * MySQL / MariaDB: every table is created with `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4` and no explicit `COLLATE` (owner decision, 2026-12-17, [[Open Questions|Open-Questions]] Q44: "use the MySQL collation everywhere"). Without the character set a table gets the default collation of the database, and joins between tables with different collations fail with `Illegal mix of collations (utf8mb4_unicode_ci,IMPLICIT) and (utf8mb4_0900_ai_ci,IMPLICIT)` ([phoss-ap#151](https://github.com/phax/phoss-ap/issues/151)); without `COLLATE` every table gets the default collation of `utf8mb4` on MySQL and MariaDB alike, while a hard-coded `utf8mb4_0900_ai_ci` does not exist on MariaDB. A table already released without it is fixed by a new migration `ALTER TABLE <name> CONVERT TO CHARACTER SET utf8mb4`, never by changing a released script. With phase 9, [[Operations]] recommends `CREATE DATABASE ... DEFAULT CHARACTER SET utf8mb4`. The report tables of peppol-reporting-support follow with [[Upstream Tasks|Upstream-Tasks]] U20.
  * Other SQL databases (SQL Server, Oracle, DB2) only if needed - the table design avoids vendor-specific features except the duplicate-skipping insert ([[ADR 0006|ADR-0006-Item-Storage]]).
* **MongoDB**
  * Access with `mongodb-driver-sync` in the version of peppol-reporting (5.15.0), through an own `MongoClient`, because transactions need `ClientSession` ([[ADR 0006|ADR-0006-Item-Storage]]); no Spring Data MongoDB.
  * The server must be a replica set (a single-node replica set is enough).
  * No Flyway: on start the collector creates its indexes (idempotent `createIndex`) and records a schema version in a collection `rc_schema`; later changes are numbered Java migration steps checked against that version.
  * **One `MongoClient` per instance.** The collector creates it, wraps it once with `new MongoClientWrapper (aClient, sDBName)` (peppol-reporting 5.0.1) and passes `() -> aWrapper` to the public constructor `PeppolReportStorageMongoDB (Supplier <? extends MongoClientWrapper>)`; `PeppolReportMongoDBHandler` is not used. The collector closes the client on shutdown ([[Upstream Tasks|Upstream-Tasks]] U12).
* The SQL report storage of peppol-reporting-support uses the same database with its own schema `report` and its own Flyway history table ([[ADR 0008|ADR-0008-Report-Storage]]), as phoss AP does.
* Tests run against real servers started by Docker Compose (like `unittest-db-docker-compose.yml` of peppol-reporting), because peppol-reporting-support refuses H2 (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q10: "docker compose like peppol reporting"; no Testcontainers); MongoDB is started with `--replSet` and initialised as a single-node replica set. Locally the PostgreSQL tests use an empty database `peppol-collector` in the PostgreSQL server that already runs on port 5432 (owner decision, 2026-12-05, Q39: "create a new empty db in the existing server on docker").
* Time stamps are stored in UTC.

## Consequences

* JDBC drivers and the Flyway database modules (`flyway-database-postgresql`, `flyway-mysql`) and the MongoDB driver are dependencies of the collector, because peppol-reporting-support has them only in test scope or as optional dependency.
* Every persistence feature (duplicate-skipping insert, run leases, period reads) has a JDBC and a MongoDB implementation and is covered by the same tests on all three stores.
