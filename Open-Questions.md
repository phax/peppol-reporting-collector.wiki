# Open Questions

## Decided

| Question | Decision |
|----------|----------|
| Separate repository or module of peppol-reporting / peppol-ap-support | Separate repository ([[ADR 0001\|ADR-0001-Separate-Application]]) |
| Application framework | Spring Boot with ph-oton, Java 21 ([[ADR 0002\|ADR-0002-Spring-Boot-and-ph-oton]]) |
| Multi-tenant | No: one Seat ID per deployment, many sources ([[ADR 0003\|ADR-0003-One-Seat-ID-per-Deployment]]) |
| mTLS with the AP certificate | Not possible (no `clientAuth` key usage); `X-Token` over HTTPS |
| Push or pull | Push from the AP, item by item or in batches of at most 100 |
| Item ID | The AP's transaction ID, as phoss AP passes it to `storeReportingItem` |
| Batch semantics | All or nothing, rejected items listed with a reason |
| Who stores the created reports | The collector, with peppol-reporting-support ([[ADR 0008\|ADR-0008-Report-Storage]]) |
| Who sends | The AP behind the sending profile: phoss AP (default), any consumer of a Redis list, or another AP through an extension ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| Redis ingestion | Redis lists, the collector takes elements with `BLPOP` ([[ADR 0014\|ADR-0014-Redis-Ingestion]]) |
| Redis report hand-off | `LPUSH` into a list, hand-off only, no feedback ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]); Redis has no `BLPUSH` command |
| Q1: item storage | Own table / collection layout, on PostgreSQL, MySQL and MongoDB ([[ADR 0006\|ADR-0006-Item-Storage]], [[ADR 0007\|ADR-0007-Database-Access]]) |
| Q2: schedule and deadline | Same rules as phoss AP (day 1 to 15), default **day 3** to spread the load; deadline end of day 15 of the following month, taken as UTC ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) |
| Q3: replacement reports | Allowed during the regular submitting period, i.e. until the deadline; OpenPeppol processes only the latest received report ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) |
| Q4: API tokens | One token per source, created in the UI ([[ADR 0005\|ADR-0005-Authentication]]) |
| Q5: test receiver | `9915:helger` by default on the test network, configurable; production is always `9925:be0848934496` ([[ADR 0009\|ADR-0009-Sending-Profile-phoss-AP]]) |
| Q21: report not sent before the deadline | Send it late anyway ("at least we tried"), marked as sent late; replacements of a handed-over report stay refused after the deadline ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) |
| Q6: retention | Items (with end user IDs) are deleted 13 months (configurable) after both reports of their period reached `HANDED_OVER`; reports and sending reports are kept forever |
| Q7: notifications | v1: dashboard and log only, `/ready` stays green; active notification (e-mail or other channels) is planned for a later version ([[Implementation Plan\|Implementation-Plan]]) |
| Q20: repeated Redis hand-off | After a crash in `SUBMITTING` the hand-off is pushed again with the same message ID; the consumer must ignore a message ID it already processed ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]) |
| Q8: ineligible document types | Skipped (not stored, envelope not rejected) with a warning in the log ([[Ingest API\|Ingest-API]]) |
| Q9: duplicates | The first entry wins; every later entry with the same source ID and item ID logs a warning, saying whether the content differs ([[Ingest API\|Ingest-API]]) |
| Q10: test databases | Docker Compose, like peppol-reporting (PostgreSQL, MySQL, MongoDB as single-node replica set, Redis); no Testcontainers ([[ADR 0007\|ADR-0007-Database-Access]]) |
| Q11: configuration prefix and package | As proposed: `peppol.collector.` and `com.helger.peppol.reportingcollector` ([[ADR 0013\|ADR-0013-Configuration]]) |
| Q12: UI languages | English only ([[Implementation Plan\|Implementation-Plan]]) |
| Q13: delivery feedback | No MLS feedback: delivery is the job of the AP; a run is final when it is handed over ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]). Refined by Q29: a profile's status query is shown and gates replacements, without changing the run state |
| Q14: items the AP could not deliver | No collector function: the AP replays them later ([[Upstream Tasks\|Upstream-Tasks]] U6), and they arrive as late items ([[ADR 0011\|ADR-0011-Schedule-and-Late-Items]]) |
| Q15: new item version after the MLS outcome | No timeline known; v1 supports item version 1 only ([[ADR 0012\|ADR-0012-Format-Versions]]) |
| Q16: `BLPOP` loss window | Keep `BLPOP` and document the gap; no `BLMOVE` ([[ADR 0014\|ADR-0014-Redis-Ingestion]]) |
| Q17: Redis lists | One list per source ([[ADR 0014\|ADR-0014-Redis-Ingestion]]) |
| Q18: AP-side Redis pusher, sending API | Outside phoss AP: a new backend in peppol-reporting ([[Upstream Tasks\|Upstream-Tasks]] U10). The collector also works without phoss AP: originally through a configurable sending API; replaced on 2026-12-03 by sending profiles (Q28) |
| Q19: Redis out list format | JSON version 1 as proposed, report XML as string ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]) |
| Q22: replacement overtaken by an older generation | A replacement is handed over only when the previous generation is final according to the status query of the sending profile; for a profile without status query the operator confirms ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| Q23: source still sending its own reports | Mandatory checklist per source; the operator confirms that the source's own reporting is off, the dashboard shows an error until then ([[Ingest API\|Ingest-API]]) |
| Q24: scope of v1 | First releasable slice: PostgreSQL, HTTP ingest, HTTP sending; MySQL, MongoDB, Redis ingest, Redis hand-off and telemetry follow as separate phases ([[Implementation Plan\|Implementation-Plan]]) |
| Run ↔ report link | By the storage ID, which peppol-reporting-support returns with a result type that names the failure cause ([[ADR 0008\|ADR-0008-Report-Storage]], [[Upstream Tasks\|Upstream-Tasks]] U14) |
| Memory of the report creation | Load test in peppol-reporting (U13, done in 5.0.1): about 350 bytes per distinct end user; TSR XML up to 37 MB at 10 million items, handled by GZip in peppol-ap-support 3.0.0 ([[ADR 0008\|ADR-0008-Report-Storage]], [[Upstream Tasks\|Upstream-Tasks]] U15) |
| Observability | ph-telemetry, as the other projects, in a late phase ([[Implementation Plan\|Implementation-Plan]]) |
| Sending profiles | "separate 'profiles' with an interface for actual 'report sending'": phoss AP is one implementation, Redis another, "and others may follow"; the interface has the sending and the async status query; Redis has no status - "we have to trust" (2026-12-03, [[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| Q26: how profile implementations are added | SPI via `ServiceLoader` ([[ADR 0016\|ADR-0016-Runtime-Extensions]]) |
| Q27: custom extensions | "a separate 'custom extensions' option like we have for phoss-ap": SPI module, ZIP layout, `LOADER_PATH=/ext`, demo module ([[ADR 0016\|ADR-0016-Runtime-Extensions]]) |
| Q28: generic configurable HTTP sending | Dropped; other APs need a profile extension or the Redis hand-off ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| Q29: use of the status query | Replacement gate and display on the dashboard; the run state still ends at `HANDED_OVER`, no automatic resend ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| Q30: profiles per deployment | Exactly one, `peppol.collector.sending.profile`; the profile ID is stored per run ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| Q31: replacements with the `redis` profile | "we have to trust" covers the delivery, not the order: every replacement needs the operator's confirmation ([[ADR 0015\|ADR-0015-Redis-Report-Hand-off]]) |
| Q32: extension points | Besides the sending profile: startup check, notification handler (the notifier of Q7) and lifecycle events, as in phoss AP ([[ADR 0016\|ADR-0016-Runtime-Extensions]]) |
| Q33: phoss AP endpoint | `/api/outbound/submit/...` only (phoss AP builds the SBDH), `custom1=peppol-reporting-collector` ([[ADR 0009\|ADR-0009-Sending-Profile-phoss-AP]]) |
| Q34: status query timing | Every 15 minutes until final, at most 30 days after the hand-over, both configurable ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| Q35: APs other than phoss AP | Need their own profile as extension jar, or the Redis hand-off with a consumer ([[ADR 0017\|ADR-0017-Sending-Profiles]]) |
| Q36: maximum report size | "We need 100mb at least for Peppol": every report storage must accept at least 100 MB ([[ADR 0008\|ADR-0008-Report-Storage]], [[Upstream Tasks\|Upstream-Tasks]] U15) |
| Q37: how to store large reports | GZip "everywhere" (every storage, report and sending report), "we need the indicator" per entry, "add to the existing flyway migration" (`V3`, not yet released) ([[ADR 0008\|ADR-0008-Report-Storage]], [peppol-ap-support#9](https://github.com/phax/peppol-ap-support/issues/9)) |
| Q38: compression threshold | "threshold of 1MB": the collector keeps the default of 1 MiB, smaller payloads are stored uncompressed ([[ADR 0008\|ADR-0008-Report-Storage]]) |
| Q39: local test database | "create a new empty db in the existing server on docker": the database `peppol-collector` lives in the existing PostgreSQL on port 5432; the Docker Compose file is for machines without one ([[ADR 0007\|ADR-0007-Database-Access]]) |
| Q40: notification and lifecycle SPIs in slice 1 | "yes add them" (2026-12-07): part of slice 1 ([[ADR 0016\|ADR-0016-Runtime-Extensions]], [[Runtime Extensions\|Runtime-Extensions]]) |
| Q41: TOTP second factor in slice 1 | "put to backlog" (2026-12-07): not needed for the release of slice 1 ([[ADR 0005\|ADR-0005-Authentication]], [[Implementation Plan\|Implementation-Plan]] backlog) |
| Q42: production mode in the Docker image | "no, not needed" (2026-12-07): the image does not set `global.production=true`; it stays a setting of the deployment ([[Operations]]) |
| Q43: package of the SPIs | "Rename the package ... Split by intent (notification, sending, collecting, ...)" (2026-12-11): `api.spi` is replaced by `api.sending` (sending profile and its value types), `api.startup` (startup check) and `api.notification` (notification and lifecycle handlers, `ReportRunInfo`); a package for collecting follows with the first collecting SPI ([[ADR 0016\|ADR-0016-Runtime-Extensions]], [[Runtime Extensions\|Runtime-Extensions]]) |
| Q44: MySQL character set and collation | "remember to use the MySQL collation everywhere" (2026-12-17, after [phoss-ap#151](https://github.com/phax/phoss-ap/issues/151)): every MySQL / MariaDB table is created with `ENGINE=InnoDB DEFAULT CHARSET=utf8mb4` and no explicit `COLLATE` ([[ADR 0007\|ADR-0007-Database-Access]]); the report tables of peppol-reporting-support follow with U20 ([[Upstream Tasks\|Upstream-Tasks]]) |

## Open

| # | Question | Impact | Current assumption |
|---|----------|--------|--------------------|
| Q25 | Completeness has no positive signal: a source that had no transactions looks like a source that cannot deliver. A watermark per source ("everything up to T delivered") in the envelope would fix it, but changes the protocol of peppol-reporting. | [[ADR 0011\|ADR-0011-Schedule-and-Late-Items]] | After v1; the silence warning stays |
