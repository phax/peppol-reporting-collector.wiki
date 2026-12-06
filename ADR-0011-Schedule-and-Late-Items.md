# ADR 0011 - Schedule, deadline, replacements and late items

Status: Accepted (owner decisions, 2026-12-02, [[Open Questions|Open-Questions]] Q2: "same rules, but use day 3 by default to share the load"; Q3: replacements "yes, during the regular period"; Q21: send late, "at least we tried"); the details below are proposed

## Context

* **Peppol rules** (read on 2026-12-02):
  * SP Operational Guideline v1.0.2 (15.01.2024), chapter 2.1: "The Reporting Period is set at 1 month. Every report on a month MUST be reported within 15 calendar days of the next month."
  * Same guideline, chapter 2.2: "On the 11th day the SP will receive a reminder by mail if the EUSR and/or the TSR is not yet received. On the 16th day the SP will receive a mail regarding non-compliance if the EUSR and/or the TSR was not received."
  * TSR and EUSR specification, section 2.2.3: if the report of one SP "is received multiple times for one Reporting Period, only the latest received document will be processed", and reports "received after the deadline (=the end of the Statistics Report Submitting Period) WILL NOT be processed". The report MUST be sent even if there were no transactions.
  * Section 2.2.1: a Reporting Period starts at 00:00:00 UTC of the first day and ends at 23:59:59 UTC of the last day. The guideline gives no time zone for the deadline.
* phoss AP creates and sends the reports of the previous month by cron: `peppol.reporting.schedule.day-of-month` (default 2, the code allows 1 to 15), `.hour` (default 6), `.minute` (default 7).
* Items arrive with a delay: the httpclient backend retries only a few times (default 5 attempts, back-off from 1 s up to at most 1 min) and then reports the failure to the AP; an AP that is down, or an inbound transaction that waits for the C4 country code, can deliver much later.
* Items that could not be delivered are replayed later by the AP ([[Upstream Tasks|Upstream-Tasks]] U6); the collector needs no extra function for them, they are late items like any other (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q14: "it can be replayed later anyway").
* The collector cannot know whether an AP had no transactions or did not deliver - the protocol has no heartbeat.

![Reporting window](images/reporting-window.png)

## Decision

* **Schedule**: the same keys and rules as phoss AP, under `peppol.collector.schedule.*`, but **day 3** by default (owner: spreads the load away from the phoss AP default day 2), 06:07, time zone UTC by default, day 1 to 15 allowed. On that date the runs (TSR, EUSR) of the previous month are created with generation 1.
  * Every instance checks at the worker interval whether the trigger time of the current month has passed and the runs of the previous month exist, and creates the missing ones (`created_by = scheduler`); the unique key makes this idempotent. A trigger time missed while every instance was down is therefore caught up until the end of the month - after the deadline the runs are sent late, in line with Q21.
* **Deadline**: end of day 15 of the following month, 23:59:59 **UTC**. The guideline names no time zone; UTC is used because the reporting periods are defined in UTC. The dashboard shows the deadline of every open period.
* **Hold mode** (`peppol.collector.schedule.hold=false` by default): when `true`, runs stop at `CREATED` and an operator releases them after checking the reports.
* **Completeness warning** instead of blocking: before building, the worker checks every enabled source; if a source's `last_submission_dt` is older than `peppol.collector.completeness.max-silence` (default 7 days), the run gets a warning (`rc_run.completeness_warning`) shown on the dashboard and in the log; a source that never submitted counts as silent, disabled sources are ignored, and without any enabled source the warning says that the report contains no items. Optional `peppol.collector.completeness.block=true` keeps the run in `PLANNED` (checked again every minute, not counted as a failed attempt) until all enabled sources were seen after the end of the period (`last_submission_dt` at or after 00:00 UTC of the first day of the next month) or an operator overrides ("build anyway" on the run page, `rc_run.completeness_override_by`); from day 11 a blocked run is shown and logged as an error, because OpenPeppol sends its reminder then. The block applies to every generation.
* **Cut-off**: a run includes every item of the period that is stored when the build starts; `items_until_dt` records the highest `received_dt` included. Implemented in two reads: first the highest `received_dt` of the period, then the items with `received_dt <= items_until_dt`, so that an item stored during the build is a late item. A period without items gives an empty report (it must be sent all the same) and no `items_until_dt`. An envelope whose transaction is still open at the first read and that carries a `received_dt` before the cut-off is neither included nor counted as late; the window is the duration of one insert transaction.
* **Late items**: items of a period whose `received_dt` is after `items_until_dt` of its latest generation are counted per period and shown on the dashboard. They are never added automatically.
* **Replacements** (new generation 2, 3, ...): an operator can create one per report type and period **until the deadline**. It includes everything stored by then, so it is always a complete report, as OpenPeppol only processes the latest one.
  * After the deadline the UI button is disabled and the worker refuses to submit a replacement of a report that was already handed over (state `FAILED` with reason "deadline passed"); the check is made when the hand-over of a run in `CREATED` starts, so a replacement that still waits at the gate at the deadline also ends as `FAILED`. A retry after `INVALID` or `FAILED` is no replacement of a handed-over report and is still sent late; late items remain visible.
  * A new generation is only submitted when the previous generation of the same report type is in a final state (`HANDED_OVER`, `FAILED`, `INVALID`), so the hand-overs keep their order. The collector does not see the AP's own retries: an AP that still retries an older generation could deliver it after the newer one, and the older one would win. Therefore a replacement is only handed over when the status query of the sending profile reports the previous generation as final, or, for a profile without status query (Redis), after the operator confirmed it ([[ADR 0017|ADR-0017-Sending-Profiles]], Q22).
* **Late sending**: if no generation of a report type was handed over before the deadline (for example after a long outage of the sending AP, or a retry after `FAILED`), the latest generation is still sent after the deadline, although OpenPeppol "WILL NOT" process it - the transmission is then on record. The dashboard marks such a run as "sent late" (`submitted_dt` after the deadline) and the log warns.

## Consequences

* With day 3 there are 12 days left for retries, held runs and replacements before the deadline.
* The operator is told about silent sources, late items and the deadline instead of getting a hidden partial report.
* In Redis mode the hand-off is final immediately; the consumer must keep the order of the out list so that the latest generation is also sent last ([[ADR 0015|ADR-0015-Redis-Report-Hand-off]]).
