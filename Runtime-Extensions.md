# Runtime Extensions

The collector can be extended without changing its code: an extension is a jar with implementations of the SPIs of the module `peppol-reporting-collector-api`, found at start through `java.util.ServiceLoader` ([[ADR 0016\|ADR-0016-Runtime-Extensions]]). This is the same mechanism as in phoss AP.

## Extension points

Package `com.helger.peppol.reportingcollector.api.spi`:

| SPI | Purpose | Cardinality |
|-----|---------|-------------|
| `IReportSendingProfileProviderSPI` | Creates a sending profile (`IReportSendingProfile`) that hands the reports over to an Access Point or another system ([[ADR 0017\|ADR-0017-Sending-Profiles]]) | One is used, selected by `peppol.collector.sending.profile`; the ID must exist exactly once, otherwise the start fails |
| `ICollectorStartupCheckSPI` | Checks configuration and environment at start; an error stops the start, a warning is logged | Many |

The notification and lifecycle SPIs of ADR 0016 are not available yet.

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

The demo module `peppol-reporting-collector-extension-demo` contains a complete example: the profile `demo-logging`, which only logs the reports (optional key `peppol.collector.sending.demo-logging.log-xml`), and a startup check.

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

At start the collector logs every sending profile it found (`Found sending profile '...'`) and the one it uses (`Using the sending profile '...'`), and the result of every startup check. An unknown or duplicate profile ID stops the start with a list of the IDs that are available.

## Breaking changes

The SPI module is a public API. An incompatible change is listed here, per version.

| Version | Change |
|---------|--------|
| - | No release yet |
