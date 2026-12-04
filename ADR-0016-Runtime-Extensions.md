# ADR 0016 - Runtime extensions via ServiceLoader SPIs and `/ext`

Status: Accepted (owner decisions, 2026-12-03, [[Open Questions|Open-Questions]] Q26: profile implementations are added via "SPI via ServiceLoader"; Q27: "We need a separate 'custom extensions' option like we have for phoss-ap"; Q32: the startup check, notification and lifecycle SPIs)

## Context

* phoss AP (since 0.10.4, wiki page "Runtime Extensions") can be extended without rebuilding the application:
  * All extension points are `java.util.ServiceLoader` SPIs in the module `phoss-ap-api` (package `com.helger.phoss.ap.api.spi`), annotated `@IsSPIInterface`; implementations carry `@IsSPIImplementation` and a `META-INF/services/<interface>` entry.
  * The Spring Boot jar of `phoss-ap-webapp` is repackaged with `<layout>ZIP</layout>`, which selects `PropertiesLauncher`; it adds every jar found in `LOADER_PATH` (or `-Dloader.path`) to the classpath. The Docker image sets `ENV LOADER_PATH=/ext` and creates `/ext` as a plain directory.
  * An extension is a *thin* jar: everything the application already ships is a `provided` dependency.
  * Two kinds of SPI: "one selected by ID" (`IDocumentForwarderProviderSPI` with `getID ()` and `createDocumentForwarder ()`, selected by `forwarding.spi.id`; the created object gets `initFromConfiguration (IConfigWithFallback, String sKeyPrefix)`) and "many" (`IAPLifecycleEventSPI`, `IAPNotificationHandlerSPI`, `IAPStartupCheckSPI`).
  * The module `phoss-ap-extension-demo` is a runnable example (implementations, registrations, `Dockerfile`, `assemble.sh`); it is not part of a deployment.
  * The built-in modules `phoss-ap-otel` and `phoss-ap-sentry` are themselves implementations of these SPIs.
  * SPI changes are listed per version as "Breaking SPI changes in x.y.z" on the wiki page.
* The same `/ext` directory also takes extra JDBC drivers.
* The collector shall be extensible the same way, first of all with sending profiles ([[ADR 0017|ADR-0017-Sending-Profiles]]).

## Decision

* The collector uses the **same mechanism as phoss AP**:
  * Maven modules (instead of the single module of the first proposal, [[Architecture Overview|Architecture-Overview]]):

    | Module | Content |
    |--------|---------|
    | `peppol-reporting-collector-api` | SPI interfaces and their value types, the build version `CCollectorVersion`; no Spring dependency; the only dependency of an extension |
    | `peppol-reporting-collector-webapp` | The Spring Boot application, ZIP layout; contains the built-in implementations, registered through `META-INF/services` like any extension |
    | `peppol-reporting-collector-extension-demo` | Example extension (a logging sending profile and a startup check), `Dockerfile`, `assemble.sh`; not part of a deployment |

  * `PropertiesLauncher` with `LOADER_PATH`; the Docker image sets `LOADER_PATH=/ext`. A jar placed there is found without further configuration.
  * A wiki page "Runtime Extensions" in the style of phoss AP: how it works, the extension points, writing, registering, loading (shell, Docker bind mount, baked image), confirming, breaking changes per version.
* **Extension points** (package `com.helger.peppol.reportingcollector.api.spi`):

  | SPI | Purpose | Cardinality | Status |
  |-----|---------|-------------|--------|
  | `IReportSendingProfileProviderSPI` | Creates the sending profile ([[ADR 0017\|ADR-0017-Sending-Profiles]]) | One, selected by `peppol.collector.sending.profile` | Accepted (Q26) |
  | `ICollectorStartupCheckSPI` | Checks configuration and environment on start; an error stops the start, a warning is logged (as `IAPStartupCheckSPI`) | Many | Accepted (Q32) |
  | `ICollectorNotificationHandlerSPI` | Failure callbacks: run `INVALID` or `FAILED`, run sent late, hand-over failed `alert-after` times, delivery status `FAILED`, silent source, run blocked from day 11, source checklist not confirmed, late items before the deadline | Many | Accepted (Q32) |
  | `ICollectorLifecycleEventSPI` | Success callbacks: envelope stored, run created, run handed over, delivery status changed | Many | Accepted (Q32) |

  * The notification SPI is the "notifier interface" planned for active notification ([[Open Questions|Open-Questions]] Q7): v1 calls it, a mail implementation can follow as an extension without changing the worker.
  * Telemetry (phase 13) can be built as a lifecycle / notification implementation, as `phoss-ap-otel` is in phoss AP.
* Every SPI of the "one selected by ID" kind is checked at start: the configured ID must exist exactly once on the classpath, otherwise the start fails (as phoss AP does for `forwarding.spi.id`).
* SPI calls are made by the collector inside its own error handling: an exception of a "many" callback is logged and never changes a run; an exception of the sending profile is a failed hand-over attempt.

## Alternatives considered

* **Spring beans** as extension mechanism: needs Spring in every extension and a component scan of foreign packages; not what phoss AP does.
* **Built-in implementations only**: every new AP product would need a collector release (owner decided against it, Q26).
* **Separate plugin class loader per extension** (isolation): more robust against version conflicts, but more complex; phoss AP uses one flat classpath and thin jars instead.

## Consequences

* The SPI module is a public API: an incompatible change is listed on the wiki page and in "News and noteworthy" of the version, as phoss AP does; there are no default methods that silently hide a new obligation.
* Extensions must be built against the collector version they run in; the parent POM is usable as BOM for the `provided` versions.
* Phase 1 created the three modules with the startup check SPI, so that the extension demo and the loading from `/ext` could be proven before any business code; phase 5 adds the sending profile SPI and a logging profile to the demo ([[Implementation Plan|Implementation-Plan]]).
