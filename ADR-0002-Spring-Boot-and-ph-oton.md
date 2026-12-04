# ADR 0002 - Spring Boot with a ph-oton UI on Java 21

Status: Accepted (owner request, 2026-12-02; `/ping` and `/ready` as in phorm-uploader, owner 2026-12-04; Spring Boot already agreed in [peppol-reporting#19](https://github.com/phax/peppol-reporting/discussions/19), Q4)

## Context

* The owner prefers Spring Boot with an embedded Tomcat over a lightweight server, because it fits into the infrastructure of most companies.
* phoss AP uses Spring Boot 4.2.0 and ph-oton 10.9.0; phorm-uploader runs a full ph-oton UI inside Spring Boot and verified the wiring in its phase 0 ([phorm-uploader ADR 0004](https://github.com/phax/phorm-uploader/wiki/ADR-0004-Spring-Boot-and-ph-oton)).
* peppol-reporting and peppol-ap-support have a Java 17 baseline; the collector is an application and can choose a higher one.

## Decision

* Java 21 as baseline (`java.version` 21), like phoss AP and phorm-uploader; build and CI also on newer JDKs.
* Spring Boot with an embedded Tomcat, packaged as one executable JAR plus a Docker image.
* ph-oton is wired exactly as in phorm-uploader (`PhotonServletConfiguration`):
  * the application's web app listener as `ServletListenerRegistrationBean`, registered before the stub (`@Order`),
  * `PhotonStubServletInitializer.registerServlets` called from a `ServletContextInitializer` (the embedded Tomcat does not run the stub's `ServletContainerInitializer`),
  * ph-oton servlets registered by class, never as Spring beans,
  * the log4j artefacts of `ph-oton-bootstrap5-stub` excluded, Spring Boot's Logback used.
* The REST endpoints (ingest API) are Spring MVC controllers, as in phoss AP; the UI is ph-oton.
* `/ping` and `/ready` are the ph-oton servlets of phorm-uploader (`PingPongServlet`, `ReadyServlet`), so they behave identically to it: same body, headers, caching and HTTP methods (owner, 2026-12-04: "as long as they behave identical"). A first version as Spring MVC controller differed in `Cache-Control`, charset and the answer to `OPTIONS`.
* Scheduling uses Spring's scheduler (`@Scheduled` / cron), as phoss AP's `SchedulerConfig`; cluster safety comes from the database, not from the scheduler ([[ADR 0010|ADR-0010-Reporting-Runs-and-HA]]).
* Because Java 21 is the baseline, dispatches over several types use `switch` with type patterns.

## Consequences

* Phase 0 of the [[Implementation Plan|Implementation-Plan]] copies the verified wiring of phorm-uploader instead of exploring it again.
* Spring Boot's own HTTP endpoints (actuator) are not covered by the ph-oton login and must be disabled or secured separately.
