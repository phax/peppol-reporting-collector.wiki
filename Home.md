Welcome to the peppol-reporting-collector wiki!

**peppol-reporting-collector** collects Peppol Reporting items from several Access Point deployments of one service provider, creates the monthly Peppol Reporting documents TSR (Transaction Statistics Report 1.0) and EUSR (End User Statistics Report 1.1) and hands them to an Access Point (phoss AP or any other with an HTTP API, or through a Redis list) that sends them to OpenPeppol.
Items arrive over HTTPS or through Redis lists; the reports can alternatively be placed into a Redis list for any sending component.
It stores its data in PostgreSQL, MySQL or MongoDB.
It is a Spring Boot application (Java 21) with a [ph-oton](https://github.com/phax/ph-oton) / ph-oton-bootstrap5 user interface, built on [peppol-reporting](https://github.com/phax/peppol-reporting) and the `peppol-reporting-support` module of [peppol-ap-support](https://github.com/phax/peppol-ap-support).

The idea and the scope come from the discussion [peppol-reporting#19 "Pluggable Reporting Data Collection Model"](https://github.com/phax/peppol-reporting/discussions/19).

Status: **design phase** - no code yet. The decisions marked "Proposed" wait for confirmation by the owner.

![System context](images/system-context.png)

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
