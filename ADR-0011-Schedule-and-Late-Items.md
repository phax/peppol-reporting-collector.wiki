# ADR 0011 - Schedule, completeness and late items

Status: Proposed - depends on the Peppol Reporting rules for deadlines and replacement reports ([[Open Questions|Open-Questions]] Q2, Q3)

## Context

* phoss AP creates and sends the reports of the previous month by cron: `peppol.reporting.schedule.day-of-month` (default 2, the code allows 1 to 15), `.hour` (default 6), `.minute` (default 7).
* Items arrive with a delay: the httpclient backend retries only a few times (default 5 attempts, back-off from 1 s up to at most 1 min) and then reports the failure to the AP; an AP that is down, or an inbound transaction that waits for the C4 country code, can deliver much later.
* The collector cannot know whether an AP had no transactions or did not deliver - the protocol has no heartbeat.
* In the discussion: "include records received before report generation; late records could be ignored or included in a replacement report while OpenPeppol's submission window remains open - we should agree on that policy" and "confirm the applicable Peppol rules".

## Decision

* **Schedule**: same keys and defaults as phoss AP, under `peppol.collector.schedule.*` (day 2, 06:07, server time zone configurable). On that date the runs (TSR, EUSR) of the previous month are created with generation 1.
* **Hold mode** (`peppol.collector.schedule.hold=false` by default): when `true`, runs stop at `CREATED` and an operator releases them after checking the reports.
* **Completeness warning** instead of blocking: before building, the worker checks every enabled source; if a source's `last_submission_dt` is older than `peppol.collector.completeness.max-silence` (default 7 days), the run gets a warning shown on the dashboard and in the log. Optional `peppol.collector.completeness.block=true` keeps the run in `PLANNED` (with retry) until all sources were seen after the end of the period or an operator overrides.
* **Cut-off**: a run includes every item of the period that is stored when the build starts; `items_until_dt` records the highest `received_dt` included.
* **Late items**: items of a period whose `received_dt` is after `items_until_dt` of its delivered generation are counted per period and shown on the dashboard. They are never added automatically.
  An operator can create a new generation (replacement) for the period, which includes everything stored by then.
* Whether and until when a replacement may be sent is checked against the Peppol Reporting specification before the replacement button is enabled ([[Open Questions|Open-Questions]] Q3).

## Consequences

* Default behaviour equals a single phoss AP: one report per month, built on day 2.
* The operator is told about silent sources and late items instead of a hidden partial report.
