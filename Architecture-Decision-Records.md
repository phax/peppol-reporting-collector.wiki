# Architecture Decision Records

| ADR | Title | Status |
|-----|-------|--------|
| [[0001\|ADR-0001-Separate-Application]] | Separate repository and application | Accepted |
| [[0002\|ADR-0002-Spring-Boot-and-ph-oton]] | Spring Boot with a ph-oton UI on Java 21 | Accepted |
| [[0003\|ADR-0003-One-Seat-ID-per-Deployment]] | One Seat ID per deployment, many sources | Accepted |
| [[0004\|ADR-0004-Ingest-API]] | Ingest API: server side of the peppol-reporting envelope | Proposed |
| [[0005\|ADR-0005-Authentication]] | One API token per source, ph-oton-security for the UI | Accepted (token model), roles proposed |
| [[0006\|ADR-0006-Item-Storage]] | Items in a collector table / collection with a unique key | Accepted |
| [[0007\|ADR-0007-Database-Access]] | PostgreSQL and MySQL with ph-db and Flyway, MongoDB with the sync driver | Accepted (databases), libraries proposed |
| [[0008\|ADR-0008-Report-Storage]] | Report storage with peppol-reporting-support | Accepted |
| [[0009\|ADR-0009-Sending-Profile-phoss-AP]] | Sending profile `phoss-ap` | Accepted, details proposed |
| [[0010\|ADR-0010-Reporting-Runs-and-HA]] | Reporting runs as a state machine with database leases | Proposed |
| [[0011\|ADR-0011-Schedule-and-Late-Items]] | Schedule, deadline, replacements and late items | Accepted, details proposed |
| [[0012\|ADR-0012-Format-Versions]] | Handling of format versions | Proposed (v1 only, Q15) |
| [[0013\|ADR-0013-Configuration]] | Configuration through ph-config | Accepted (prefix, package), rest proposed |
| [[0014\|ADR-0014-Redis-Ingestion]] | Item ingestion from Redis lists (BLPOP) | Accepted, details proposed |
| [[0015\|ADR-0015-Redis-Report-Hand-off]] | Sending profile `redis`: hand-off through a Redis list (LPUSH, no feedback) | Accepted |
| [[0016\|ADR-0016-Runtime-Extensions]] | Runtime extensions via ServiceLoader SPIs and `/ext` | Accepted, extension points beyond the sending profile proposed |
| [[0017\|ADR-0017-Sending-Profiles]] | Sending profiles | Accepted, interface details proposed |

"Accepted" means decided by the project owner (in the discussion [peppol-reporting#19](https://github.com/phax/peppol-reporting/discussions/19) or directly); "Proposed" means derived from the source code of the libraries and awaiting confirmation.
Each ADR names the open points it depends on in [[Open Questions|Open-Questions]].
