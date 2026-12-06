Welcome to the peppol-reporting-collector wiki!

**peppol-reporting-collector** collects Peppol Reporting items from several Access Point deployments of one service provider, creates the monthly Peppol Reporting documents TSR (Transaction Statistics Report 1.0) and EUSR (End User Statistics Report 1.1) and hands them over through a sending profile to an Access Point that sends them to OpenPeppol: phoss AP, any consumer of a Redis list, or another AP through a runtime extension.
Items arrive over HTTPS or through Redis lists.
It stores its data in PostgreSQL, MySQL or MongoDB.
It is a Spring Boot application (Java 21) with a [ph-oton](https://github.com/phax/ph-oton) / ph-oton-bootstrap5 user interface, built on [peppol-reporting](https://github.com/phax/peppol-reporting) and the `peppol-reporting-support` module of [peppol-ap-support](https://github.com/phax/peppol-ap-support).

The idea and the scope come from the discussion [peppol-reporting#19 "Pluggable Reporting Data Collection Model"](https://github.com/phax/peppol-reporting/discussions/19).

Status: **implementation**, slice 1 - phases 0 (Spring Boot + ph-oton wiring), 1 (skeleton with runtime extensions), 2 (PostgreSQL store), 3 (sources and ingest API), 4 (report creation), 6 (scheduler and HA) and 7 (UI with dashboard) are done, phase 8 (hardening and documentation) is done except the release; phase 5 (sending profiles) is implemented; its acceptance test against a phoss AP in the test network is in the backlog until phoss AP 0.15.0 is released ([[Implementation Plan|Implementation-Plan]]). The decisions marked "Proposed" wait for confirmation by the owner.

![System context](images/system-context.png)

## Using the collector

* [[User Guide|User-Guide]] - roles, sources and their checklist, dashboard, monthly cycle, run actions
* [[Operations]] - Docker image, `/ping` and `/ready`, several instances, sizing, data retention
* [[Runtime Extensions|Runtime-Extensions]] - writing and loading a sending profile or startup check
* [[Security Review|Security-Review]] - findings of the review of slice 1 and their resolution

## Planning

* [[Architecture Overview|Architecture-Overview]] - goal, components, flows, stack
* [[Ingest API|Ingest-API]] - the REST API the Access Points call, and the Redis channel
* [[Data Model|Data-Model]] - tables / collections of the collector (PostgreSQL, MySQL or MongoDB)
* [[Configuration]] - proposed configuration keys
* [[Implementation Plan|Implementation-Plan]]
* [[Open Questions|Open-Questions]]
* [[Upstream Tasks|Upstream-Tasks]] - changes needed in peppol-reporting, peppol-ap-support and phoss-ap

## Architecture Decision Records

* [[Decision Records|Architecture-Decision-Records]]
