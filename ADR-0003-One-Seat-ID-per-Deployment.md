# ADR 0003 - One Seat ID per deployment, many sources

Status: Accepted (proposed in [peppol-reporting#19](https://github.com/phax/peppol-reporting/discussions/19) Q2, agreed by the owner)

## Context

* TSR and EUSR are created per reporting service provider; the provider is identified by its Seat ID (`reportingServiceProviderID`, scheme `CertSubjectCN`).
* The Seat ID can be derived from every item: `PeppolReportingItem.getReportingServiceProviderID ()` returns C2 when sending and C3 when receiving.
* One provider can run several AP deployments that share the Seat ID; the Seat ID therefore does not identify the deployment.
  The deployment is identified by the **source ID** of the envelope.
* A collector for several providers (multi-tenant) was considered "probably not needed" in the discussion.

## Decision

* A collector deployment serves exactly **one** Seat ID (configuration `peppol.collector.seatid`).
* It accepts items from any number of **sources** (AP deployments), each registered with a source ID ([[ADR 0005|ADR-0005-Authentication]]).
* Every envelope and every item must match the configured Seat ID ([[Ingest API|Ingest-API]]); items of another provider are rejected.
* The tables have no Seat ID column. A provider with several Seat IDs runs one collector per Seat ID (separate database or schema).

## Consequences

* Simple data model and authorisation: a token only has to be bound to a source, not to a provider.
* Multi-tenancy can be added later by a Seat ID column in `rc_source`, `rc_item` and `rc_run` and a Seat ID per source; nothing in the API changes, because the envelope already carries the Seat ID.
