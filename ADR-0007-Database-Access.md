# ADR 0007 - ph-db and Flyway, PostgreSQL and MySQL

Status: Proposed

## Context

* phoss AP uses `ph-db-jdbc` and `ph-db-flyway` with Flyway 13.13.0, no JPA and no Spring Data; PostgreSQL is the default, MySQL is supported, H2 is used for tests, DB2 is experimental.
* peppol-reporting-support stores reports with ph-db (`PeppolReportSQLHandler`, `PeppolReportStorageSQL`) and runs its own Flyway migration; it accepts MySQL, PostgreSQL, SQL Server, DB2 and Oracle, **not** H2.
* Atomic claims in phoss AP are conditional `UPDATE ... WHERE ...` statements and `SELECT ... FOR UPDATE SKIP LOCKED`.

## Decision

* Database access with ph-db (`DBExecutor`, `performInTransaction`), the same library family as phoss AP and peppol-reporting-support; no JPA, no Spring Data, no Spring `JdbcTemplate`.
* Schema migration with Flyway via `ph-db-flyway`, scripts per database type in `db/collector-<dbtype>/`, own history table.
* Supported databases in v1: **PostgreSQL** and **MySQL**, the two databases phoss AP supports in production. Others (SQL Server, Oracle, DB2) only if needed - the table design avoids vendor-specific features except the duplicate-skipping insert ([[ADR 0006|ADR-0006-Item-Storage]]).
* The report storage of peppol-reporting-support uses the same database with its own schema `report` and its own Flyway history table ([[ADR 0008|ADR-0008-Report-Storage]]), as phoss AP does.
* Tests run against real databases started by Docker Compose (like `unittest-db-docker-compose.yml` of peppol-reporting), because peppol-reporting-support refuses H2 ([[Open Questions|Open-Questions]] Q10).
* Time stamps are stored in UTC.

## Consequences

* JDBC drivers and the Flyway database modules (`flyway-database-postgresql`, `flyway-mysql`) are dependencies of the collector, because peppol-reporting-support has them only in test scope.
