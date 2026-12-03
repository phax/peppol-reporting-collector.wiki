# ADR 0017 - Sending profiles

Status: Accepted (owner decisions, 2026-12-03, [[Open Questions|Open-Questions]]: sending profiles behind one interface with "the sending feature and the async 'query status'"; Q28: the generic configurable HTTP sending is dropped; Q29: the status query gates replacements and is shown on the dashboard; Q30: exactly one profile per deployment; Q26: implementations via SPI; Q31: replacements with a profile without status query need the operator's confirmation; Q34: status query every 15 minutes, at most 30 days; Q35: other APs need an extension or the Redis hand-off); the exact method signatures below are proposed

## Context

* So far the hand-over had two hard-wired modes: a configurable HTTP request ([[ADR 0009|ADR-0009-Sending-Profile-phoss-AP]] in its earlier form) and `LPUSH` into a Redis list ([[ADR 0015|ADR-0015-Redis-Report-Hand-off]]). The optional status check for replacements (Q22) was a set of extra HTTP keys.
* The owner wants a profile per kind of "report sending": phoss AP is one implementation, Redis another, "and others may follow". A Redis hand-off has no status to query - "we have to trust".
* `PeppolReportingSupport.sendPeppolReport` calls an `IPeppolReportSenderCallback (IDocumentTypeIdentifier, IProcessIdentifier, String sMessagePayload)` and returns a `PeppolReportSendingResult` without the detail of a failure ([[ADR 0008|ADR-0008-Report-Storage]]).

## Decision

* A **sending profile** is the only way a report leaves the collector. Profiles are created by `IReportSendingProfileProviderSPI` implementations ([[ADR 0016|ADR-0016-Runtime-Extensions]]):

```java
@IsSPIInterface
public interface IReportSendingProfileProviderSPI
{
  // stable ID used in the configuration, e.g. "phoss-ap"
  @NonNull @Nonempty String getID ();

  @NonNull IReportSendingProfile createSendingProfile ();
}

public interface IReportSendingProfile
{
  // reads its own keys below "peppol.collector.sending.<ID>."
  @NonNull ESuccess initFromConfiguration (@NonNull IConfigWithFallback aConfig, @NonNull String sKeyPrefix);

  // hands one report over; must be safe to repeat with the same message ID
  @NonNull ReportSendingResult sendReport (@NonNull ReportToSend aReport);

  boolean isStatusQuerySupported ();

  // only called when isStatusQuerySupported () is true
  @NonNull ReportDeliveryStatus queryDeliveryStatus (@NonNull ReportToSend aReport);
}
```

| Type | Content |
|------|---------|
| `ReportToSend` | Message ID (UUID, created by the collector), report type, period, generation, sender, receiver, document type and process ID, C1 country code, report XML |
| `ReportSendingResult` | Handed over yes / no; for "no": error text for `last_error` and whether a retry makes sense; a text for the stored sending report |
| `ReportDeliveryStatus` | `EReportDeliveryStatus` (`IN_PROGRESS`, `SENT`, `FAILED`, `UNKNOWN`) plus the raw value of the AP for display (e.g. `permanently_failed`) |

* `SENT` and `FAILED` are final. `UNKNOWN` (e.g. the AP does not know the message ID) is not final.
* **One profile per deployment** (Q30): `peppol.collector.sending.profile` = `phoss-ap` (default) or `redis` or the ID of an extension. The ID is stored per run in `rc_run.sending_profile`, so a later switch does not confuse old runs.
* **Built-in profiles**:

  | ID | Sending | Status query | ADR |
  |----|---------|--------------|-----|
  | `phoss-ap` | `POST /api/outbound/submit/...` of a phoss AP | Yes: `GET /api/outbound/status/{sbdhInstanceID}` | [[ADR 0009\|ADR-0009-Sending-Profile-phoss-AP]] |
  | `redis` | `LPUSH` into the out list | No - the consumer is trusted | [[ADR 0015\|ADR-0015-Redis-Report-Hand-off]] |

  Any other AP product gets its own profile as an extension; there is no generic, configurable HTTP profile (Q28).
* **Process**: the worker sets `SUBMITTING` with the message ID, then calls `sendPeppolReport` with a callback adapter that builds the `ReportToSend`, calls `sendReport` and keeps its result. Not handed over → the adapter throws, the run stays `SUBMITTING` with `last_error`, retry after back-off; the dashboard shows an error after `peppol.collector.sending.alert-after` attempts. Handed over → `HANDED_OVER`; the sending report stored by peppol-reporting-support is the profile's text.
* **Status query** (Q29), only for profiles that support it:
  * The worker queries the latest handed-over generation of each report type of a period every `peppol.collector.sending.status-interval` (default `15m`) until the status is final, but not longer than `peppol.collector.sending.status-max-age` (default `30d`) after the hand-over. The result goes to `rc_run.delivery_status`, `delivery_status_raw` and `delivery_status_dt`.
  * **Display**: the dashboard and the run page show the delivery status; `FAILED` is shown as an error (and goes to the notification SPI, [[ADR 0016|ADR-0016-Runtime-Extensions]]). The run state does **not** change: the run stays `HANDED_OVER`, and the collector never resends on its own - the operator decides, e.g. with a new generation until the deadline.
  * **Gate for replacements** ([[ADR 0011|ADR-0011-Schedule-and-Late-Items]], Q22): a new generation in `CREATED` is handed over only when the previous generation's delivery status is final. `UNKNOWN` or a failed query keeps it waiting; the operator can release it ("hand over anyway", `rc_run.release_confirmed_by`).
  * A profile without status query (Redis): no delivery status is shown ("handed over, delivery not tracked"), and every replacement needs the operator's confirmation.

## Alternatives considered

* **Generic HTTP profile** (method, URL template, headers, with or without SBDH, JSON pointer for the status): covers APs without own code, but is a configuration language of its own and cannot map an AP's status values reliably; dropped by the owner (Q28).
* **Several profiles with fallback**: two channels could deliver generations out of order; not chosen (Q30).
* **Full delivery tracking with further run states** (`DELIVERED`, `DELIVERY_FAILED`): not chosen (Q29); delivery stays the job of the AP (Q13), the status is information.

## Consequences

* This ADR replaces the transmission modes `http` / `redis` (`peppol.collector.transmission.mode`) and the `peppol.collector.http.*` keys ([[Configuration]]).
* Q18 ("the sending API must also be configurable") is replaced: an AP other than phoss AP needs a profile implementation (an extension jar) or the Redis hand-off with a consumer.
* The status query is a poll - an exception to Q13 ("No polling needed") that the owner accepted with Q29 for display and the replacement gate only.
