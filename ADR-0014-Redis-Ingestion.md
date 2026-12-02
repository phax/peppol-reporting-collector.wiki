# ADR 0014 - Item ingestion from Redis lists (BLPOP)

Status: Accepted (owner, 2026-12-02: "it should use BLPOP to get ingestion data"; Q16: keep `BLPOP` and document the gap; Q17: "one list per source"); the other details are proposed

## Context

* Besides the HTTP API ([[ADR 0004|ADR-0004-Ingest-API]]), APs shall be able to deliver their items through Redis, and the collector takes them with `BLPOP`.
* `peppol-reporting-backend-redis` (peppol-reporting 5.0.0, Jedis 8.1.0) is a **storage** backend, not a queue:
  each item is a hash `peppol:reporting:item:<n>` plus a per-day list `peppol:reporting:YYYYMMDD`. The item ID is ignored, there is no source ID, and nothing is ever removed.
  It cannot serve as an ingestion queue, so a new AP-side component is needed ([[Upstream Tasks|Upstream-Tasks]] U10).
* `BLPOP` removes the element atomically and blocks until an element arrives or the timeout ends; it accepts several keys and serves the first non-empty one in the given order.
  With several clients blocking on the same key, each element goes to exactly one client.
* Jedis 8.1.0 `RedisClient` (`UnifiedJedis`) offers `blpop (double, String...)` returning `KeyValue <String, String>`, `rpush`, `lpush` and `blmove`.

![Redis flows](images/redis-flows.png)

## Decision

### Format and keys

* Every list element is **one envelope JSON v1**, exactly the body of the HTTP API (`PeppolReportingEnvelopeJsonHelper`), with 1 to 100 items.
* One list per source: `<prefix>in:<source ID>`, default prefix `peppol:collector:` (configurable) (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q17).
* The AP appends with `RPUSH`; together with `BLPOP` this keeps the order (FIFO).

### Authentication

* There is no token: the binding "source ↔ key" replaces it. Each source gets its own Redis ACL user that may only push to its own list, for example
  `ACL SETUSER ap-cluster-a on >secret ~peppol:collector:in:5f0c6b1e-... +rpush +ping`.
* The collector uses its own Redis user with `+blpop +lpush +rpush +lrange +ltrim +llen` on `~peppol:collector:*`.
* The `sourceid` of the envelope must equal the source ID in the key, otherwise the envelope is rejected.

### Consumer

* Every collector instance runs one consumer thread with its own connection: `BLPOP <timeout 5 s> <keys of all enabled sources>`.
  The key list is re-read from `rc_source` every minute; the order is rotated on each call so that a busy source cannot starve the others.
* The popped envelope runs through **the same checks and the same storage code** as the HTTP API: one transaction, duplicates by (source ID, item ID) are skipped ([[ADR 0006|ADR-0006-Item-Storage]]); `rc_source.last_submission_dt` is updated.
* Outcomes:

| Outcome | HTTP equivalent | Action |
|---------|-----------------|--------|
| Stored (with or without duplicates) | 200 | nothing more |
| Invalid items, unparseable element, wrong version, Seat ID or source ID mismatch | 400 / 403 | `RPUSH` to `<prefix>rejected:<source ID>` of a JSON object with the original element, the response (`PeppolReportingSubmissionResponse` or `{"error":...}`) and the time; log warning; the dashboard shows the count per source |
| Database not available, instance shutting down | 503 | `LPUSH` the element back to the **head** of its list, pause the consumer with exponential back-off |

* The rejected list is visible in the UI (count, latest entries via `LRANGE`); an operator can discard entries. The AP is not informed - unlike the HTTP channel there is no response, so rejected items must be fixed on the AP side and pushed again with the same item ID.
* A disabled source is no longer polled; its elements stay in Redis until it is enabled again.

### Both channels

* HTTP and Redis can be active at the same time (`peppol.collector.ingest.http.enabled`, `peppol.collector.ingest.redis.enabled`). A source may use either; the item key (source ID, item ID) is the same, so switching a source from one channel to the other is safe.

## Known weakness

`BLPOP` deletes the element before the collector has stored it. If the instance dies between the pop and the database commit, that envelope is **lost**; the AP considers it delivered.
`BLMOVE <in> <processing> LEFT RIGHT` with an `LREM` after the commit would close this gap (reliable queue pattern) at the cost of a recovery job for orphaned processing entries.
Not used: the owner decided to keep `BLPOP` and document the gap (2026-12-02, [[Open Questions|Open-Questions]] Q16). Operators who cannot accept it use the HTTP channel, which has no loss window.

The AP-side component that pushes to Redis is outside phoss AP, so that every AP can use it: a new backend in peppol-reporting ([[Upstream Tasks|Upstream-Tasks]] U10; owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q18).

## Consequences

* Redis must run with persistence (AOF `appendonly yes`), otherwise a Redis restart loses everything not yet consumed.
* Redis becomes part of the operation (HA via Redis Sentinel or a managed Redis); the collector stays stateless towards it.
* Tests need a Redis in Docker Compose next to PostgreSQL and MySQL.
