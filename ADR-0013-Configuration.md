# ADR 0013 - Configuration through ph-config

Status: Accepted for prefix and package (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q11: "as proposed"); the rest proposed

## Context

* peppol-reporting-support and the backends of peppol-reporting are configured through ph-config `IConfig` (for example `peppol.report.jdbc.*`); `PeppolReportSQLHandler (IConfig)` takes it directly.
* phorm-uploader and phoss AP read their keys through ph-config: `application.properties` on the classpath, system properties, environment variables (dots become underscores, upper case).

## Decision

* All own keys are read through ph-config with the prefix `peppol.collector.` (root package `com.helger.peppol.reportingcollector`); a typed `CollectorConfig` wraps them.
* The keys of the libraries keep their own names: `peppol.report.jdbc.*` / `peppol.report.flyway.*` for the report storage.
  The collector's own database keys `peppol.collector.jdbc.*` / `peppol.collector.flyway.*`; the `peppol.report.jdbc.*` keys default to the same database, as in phoss AP.
* Spring Boot keys (`server.port`, ...) stay Spring Boot keys.
* Secrets (the token of the sending profile, database passwords) only from configuration or environment, never shown in the UI or logged.
* Source tokens are not configuration: they are created in the UI and stored as hashes ([[ADR 0005|ADR-0005-Authentication]]).

## Consequences

* One configuration mechanism across collector, libraries and the related phax applications.
* The full list of keys is maintained on the [[Configuration]] page.
