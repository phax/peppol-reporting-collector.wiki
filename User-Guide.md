# User Guide

The UI of the collector is in English and needs a login. It has three pages - "Start" (the dashboard), "Sources" and "Runs" - and the administration pages of ph-oton.

## Roles

| Role | May | Predefined group |
|------|-----|------------------|
| `viewer` | See the dashboard, sources, runs, reports and sending reports | Viewers |
| `operator` | Create runs and replacements, hold and release runs, "hand over anyway", "build anyway" | Operators (with `viewer`) |
| `admin` | Sources and their tokens, users, settings | Administrators (all roles) |

Change the password of the predefined administrator after the first login: the start page warns as long as it is the default, and with `global.production=true` the collector refuses to start with it.

## Sources

Every Access Point deployment that delivers items is a source ([[Ingest API\|Ingest-API]]).

1. **Create the source** (admin): the token is shown **once**; only its hash is stored. Configure it in the AP together with the URL, the Seat ID and the source ID.
2. **Work through the checklist** for every source - it is mandatory, because OpenPeppol only processes the latest report it receives, and an AP that still sends its own reports overrides the complete report of the collector:
   1. Own report creation and sending switched off (phoss AP: `peppol.reporting.schedule.enabled=false`).
   2. Reporting backend set to the collector, with Seat ID and source ID.
   3. Token stored in the AP.
   4. A test transaction shows up in "last submission" of the source.
3. **Confirm own reporting is off** on the source page. The dashboard shows an error for every enabled source without this confirmation.

"Replace token" creates a new token and invalidates the old one at once. A disabled source can no longer submit and is ignored by the completeness check.

## Dashboard

The start page shows:
* **Attention** - everything an operator has to look at, errors first: sources without confirmed checklist, silent sources, reports that are `INVALID` or `FAILED`, hand-overs that failed `peppol.collector.sending.alert-after` times, reports the AP could not deliver, reports sent after the deadline, builds that wait for silent sources, replacements that wait for the AP, held runs, and late items while a replacement is still possible.
* **Periods** - the current month and the last three, with deadline, latest generation, state, delivery status, hand-over time, item count and late items per report.
* **Sources** - enabled, last submission, checklist confirmation and status (ok, silent, disabled).

## Monthly cycle

1. From day 3 of the month (`peppol.collector.schedule.*`) the runs of the previous month (TSR and EUSR, generation 1) exist; nobody has to start them.
2. Before the build, the collector checks the sources: silent sources are noted on the run. With `peppol.collector.completeness.block=true` the build waits until every enabled source submitted after the end of the period; an operator can choose **Build anyway**.
3. The report is built from every item of the month that is stored at that moment, validated and stored. An `INVALID` report is never sent - fix the cause and create a new generation.
4. The report is handed over to the sending profile. The run ends at `HANDED_OVER`; the delivery status of the AP (if the profile can query it) is shown next to it.
5. **Deadline**: the end of day 15 of the following month (UTC). OpenPeppol reminds missing reports on day 11 and does not process reports received after the deadline.

## Runs

The page "Runs" lists every report; the view of a run shows its state, the completeness check, the stored report XML and the sending report.

| Action | When | Effect |
|--------|------|--------|
| Create report | The period is over and the latest generation is `INVALID` or `FAILED`, or there is none | A new run in `PLANNED`; the worker builds it within a minute |
| Create replacement | The latest generation was handed over and the deadline has not passed | A new generation with every item stored by then, for example after late items arrived. It is handed over only when the AP reports the previous generation as delivered |
| Hold / Release | The run is `PLANNED` or `CREATED` | A held run is built, but not handed over until it is released ("create only") |
| Hand over anyway | A replacement waits, because the delivery status of the previous generation is not final or not known | The replacement is handed over now. If the AP still sends the older generation afterwards, that one wins |
| Build anyway | The build waits for silent sources | The report is built now; items that arrive later are late items |

After the deadline a replacement of a handed-over report is refused (`FAILED`, "deadline passed"). A report that was never handed over is still sent after the deadline and marked as "sent late".
