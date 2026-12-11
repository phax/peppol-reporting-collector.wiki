# Runtime Extensions

The collector can be extended without changing its code: an extension is a jar with implementations of the SPIs of the module `peppol-reporting-collector-api`, found at start through `java.util.ServiceLoader` ([[ADR 0016\|ADR-0016-Runtime-Extensions]]). This is the same mechanism as in phoss AP.

## Extension points

The SPIs are grouped by purpose into the packages below `com.helger.peppol.reportingcollector.api`: `sending` (the sending profile with its value types), `startup` (the startup checks) and `notification` (notification and lifecycle handlers with `ReportRunInfo`).

| SPI | Package | Purpose | Cardinality |
|-----|---------|---------|-------------|
| `IReportSendingProfileProviderSPI` | `sending` | Creates a sending profile (`IReportSendingProfile`) that hands the reports over to an Access Point or another system ([[ADR 0017\|ADR-0017-Sending-Profiles]]) | One is used, selected by `peppol.collector.sending.profile`; the ID must exist exactly once, otherwise the start fails |
| `ICollectorStartupCheckSPI` | `startup` | Checks configuration and environment at start; an error stops the start, a warning is logged | Many |
| `ICollectorNotificationHandlerSPI` | `notification` | Is told about everything that needs an operator - the findings of the dashboard and the log. A mail or chat notification is an implementation of it | Many |
| `ICollectorLifecycleEventSPI` | `notification` | Is told about the positive events: envelopes stored, runs created, reports created and handed over, delivery status changes. For metrics and audit trails | Many |

## Notification and lifecycle handlers

Each callback is made **once per event**, also with several instances: by the instance that stored the change, after it was stored. The callbacks are synchronous - in the thread of the worker or of the ingest request - so a handler that needs time (sending a mail) hands the work over to its own thread. An exception of a handler is logged and changes nothing; the other handlers are still called. A run is identified by `ReportRunInfo`: run ID (as on the page "Runs"), report type ID (`tsr10`, `eusr11`), period and generation.

`ICollectorNotificationHandlerSPI`:

| Callback | When |
|----------|------|
| `onRunInvalid (run, errors)` | The report was created but is invalid; it is never sent |
| `onRunFailed (run, error)` | A run ended in `FAILED`, e.g. a replacement that could not be handed over before the deadline |
| `onHandOverFailing (run, failedAttempts, error)` | Once, when the failed hand-over attempts reach `peppol.collector.sending.alert-after`; the collector keeps trying |
| `onRunSentLate (run, deadlineEnd)` | A report was handed over after the deadline |
| `onDeliveryFailed (run, rawStatus)` | The status query of the sending profile reports `FAILED` |
| `onRunBuildBlocked (run, reason)` | From day 11 the build still waits for silent sources (`peppol.collector.completeness.block=true`); again only if the reason changes |
| `onSourceSilent (sourceID, lastSubmission)` | Once, when an enabled source has not submitted for `peppol.collector.completeness.max-silence` (or never submitted); again after it submitted and became silent once more. Checked at the worker interval by the instances with `peppol.collector.worker.enabled=true` |
| `onSourceChecklistNotConfirmed (sourceID, run)` | A report was created while an enabled source has no confirmation that its own report creation is switched off |
| `onLateItems (run, sourceID, count, deadlineEnd)` | An envelope stored items of a period whose latest report was already created, before the deadline - a replacement is still possible |

`ICollectorLifecycleEventSPI`:

| Callback | When |
|----------|------|
| `onEnvelopeStored (sourceID, stored, duplicates, skipped)` | An envelope was accepted |
| `onRunCreated (run, createdBy)` | The monthly trigger (`scheduler`) or an operator created a run |
| `onReportCreated (run, reportID, itemCount)` | A valid report was created and stored |
| `onRunHandedOver (run, messageID, profileID)` | The sending profile took the report |
| `onDeliveryStatusChanged (run, status, rawStatus)` | The status query reported a new delivery status |

Every method must be implemented; there are no default methods (ADR 0016).

## A sending profile

```java
public final class MyProfileProviderSPI implements IReportSendingProfileProviderSPI
{
  public String getID ()
  {
    // Selected with peppol.collector.sending.profile=my-ap
    return "my-ap";
  }

  public IReportSendingProfile createSendingProfile ()
  {
    return new MyProfile ();
  }
}
```

`IReportSendingProfile`:

| Method | Contract |
|--------|----------|
| `initFromConfiguration (aConfig, sKeyPrefix)` | Called once at start, with the collector's configuration and the prefix `peppol.collector.sending.<ID>.` of the profile's own keys. `FAILURE` stops the start; log the reason, never a secret |
| `sendReport (ReportToSend)` | Hand one report over. `ReportToSend` carries message ID, report type, period, generation, sender, receiver, document type, process, C1 country code and the report XML. Return `ReportSendingResult.handedOver (sendingReport)` or `notHandedOver (errorText)`; an exception counts as "not handed over". The collector repeats a failed or unclear attempt with the **same message ID** - use it to avoid a second transmission where possible |
| `isStatusQuerySupported ()` | `false`: every replacement needs the confirmation of an operator ("hand over anyway") |
| `queryDeliveryStatus (sMessageID)` | Only called if supported: `IN_PROGRESS`, `SENT`, `FAILED` or `UNKNOWN` with the raw value of the AP, or `null` if the query failed |

The demo module `peppol-reporting-collector-extension-demo` contains a complete example: the profile `demo-logging`, which only logs the reports (optional key `peppol.collector.sending.demo-logging.log-xml`), a startup check, and a notification and a lifecycle handler that only log.

## Building

* Depend on `peppol-reporting-collector-api` with scope `provided`, in the version of the collector it runs in; the parent POM can be imported as BOM for the versions of the libraries the collector already ships.
* Build a thin jar: only the own classes and libraries the collector does not contain.
* Register every implementation in `META-INF/services/<fully qualified SPI interface name>`.

## Loading

The executable jar uses the ZIP layout of Spring Boot (`PropertiesLauncher`): every jar in the directories of the environment variable `LOADER_PATH` is added to the classpath.

| Way | How |
|-----|-----|
| Shell | `LOADER_PATH=/opt/collector/ext java -jar peppol-reporting-collector-webapp-<version>.jar` |
| Docker, bind mount | `docker run -v /opt/collector/ext:/ext ...` - the image sets `LOADER_PATH=/ext` |
| Docker, own image | `FROM peppol-reporting-collector:<version>` and `COPY my-extension.jar /ext/` - see `Dockerfile` and `assemble.sh` of the demo module |

The same directory takes additional JDBC drivers.

## Confirming

At start the collector logs every sending profile it found (`Found sending profile '...'`) and the one it uses (`Using the sending profile '...'`), the result of every startup check, and every notification and lifecycle handler found (`Found notification handler ...`, `Found lifecycle event handler ...`). An unknown or duplicate profile ID stops the start with a list of the IDs that are available.

## Breaking changes

The SPI module is a public API. An incompatible change is listed here, per version.

| Version | Change |
|---------|--------|
| - | No release yet |
