# ADR 0001 - Separate repository and application

Status: Accepted (owner, discussion [peppol-reporting#19](https://github.com/phax/peppol-reporting/discussions/19), 2026-11)

## Context

Several places were discussed for the collector:

1. Inside phoss AP, as a "Reporting Master" role ([phoss-ap#133](https://github.com/phax/phoss-ap/pull/133), pull based).
2. As an optional module of peppol-reporting.
3. As a module of peppol-ap-support.
4. As its own repository.

Facts from the code:

* peppol-reporting is used by several AP products and must stay a library; it has no report storage and no AS4 sending.
* Report storage and the sending abstraction (`PeppolReportingSupport`, `IPeppolReportStorage`, `IPeppolReportSenderCallback`) live in `peppol-reporting-support` of peppol-ap-support, which depends on peppol-reporting.
  A collector module inside peppol-reporting that uses peppol-ap-support would create a cycle between the repositories.
* The owner's position: the collector does not belong into phoss AP; phoss AP stays responsible for the AS4 transmission only.

## Decision

* The collector is its own repository `phax/peppol-reporting-collector` and its own deployable application.
* Dependency direction: collector → peppol-ap-support (`peppol-reporting-support`) → peppol-reporting. No library depends on the collector.
* The collector hands the reports over through a sending profile ([[ADR 0017|ADR-0017-Sending-Profiles]]): the built-in `phoss-ap` profile uses the HTTP API of phoss AP ([[ADR 0009|ADR-0009-Sending-Profile-phoss-AP]]), other APs are connected by an extension ([[ADR 0016|ADR-0016-Runtime-Extensions]]) or the Redis hand-off; there is no compile dependency on phoss AP.
* The AP side needs no new code in the collector repository: it uses `peppol-reporting-backend-httpclient` from peppol-reporting.

## Consequences

* Own release cycle; the collector follows releases of peppol-reporting and peppol-ap-support.
* Changes that other AP products also need (item key, read access to stored reports) go upstream ([[Upstream Tasks|Upstream-Tasks]]), not into the collector.
* Any AP product that uses peppol-reporting 5.0.0 or later can be a source, not only phoss AP.
