# ADR 0005 - One API token per source, ph-oton-security for the UI

Status: Accepted for the token model (owner decision, 2026-12-02, [[Open Questions|Open-Questions]] Q4: one token "per source"); UI roles proposed

## Context

* Peppol AP certificates cannot be used for mTLS, because they lack the key usage `clientAuth` (owner, discussion [peppol-reporting#19](https://github.com/phax/peppol-reporting/discussions/19)).
* The discussion agreed on a token in the HTTP header `X-Token` over HTTPS, as phorm and phoss AP use it (phoss AP: `phase4.api.requiredtoken`, 401 with `{"error":"Invalid or missing API token"}`).
* The httpclient backend sends one fixed token per AP (`peppol.reporting.httpclient.token`).
* The envelope carries a self-declared source ID; with one shared token, any AP could submit items under another source ID and break the deduplication.
* The UI needs login and roles; phorm-uploader uses ph-oton-security without Spring Security ([phorm-uploader ADR 0002](https://github.com/phax/phorm-uploader/wiki/ADR-0002-Authentication)).

## Decision

### API

* Every source has **its own token**. An administrator creates a source in the UI (source ID, display name); the collector generates a random token (at least 32 bytes from `SecureRandom`, URL-safe Base64) and shows it **once**.
* Only the SHA-256 hash of the token is stored (`rc_source.token_hash`); a plain hash is sufficient because the token is random and long.
  The comparison is done on the hash with `MessageDigest.isEqual`.
* The token determines the source; the `sourceid` of the envelope must match it (403 otherwise).
* A token can be rotated (new token, old one invalid at once) and a source can be disabled (401).
* HTTPS is required in production; TLS is terminated by the collector or a reverse proxy. IP allow lists are left to the network.
* The Redis channel has no token: a Redis ACL user per source that may only push to its own list takes its place ([[ADR 0014|ADR-0014-Redis-Ingestion]]).

### UI

* ph-oton-security with the user management pages of ph-oton-bootstrap5-pages; no Spring Security.
* Every page except the login is behind login. Optional TOTP second factor per user, as in phorm-uploader.
  Implemented in slice 1: every UI page and the Ajax functions of ph-oton need a login; open without login are the login page (`/public`), `/ping`, `/ready`, the ingest API (token of the source) and its OpenAPI description. The TOTP second factor is not implemented yet; it is in the [[Implementation Plan|Implementation-Plan]] backlog and not needed for the release of slice 1 (owner decision, 2026-12-07, [[Open Questions|Open-Questions]] Q41: "put to backlog"). Report XML and sending report are shown to `operator` only; failed logins are delayed ([[Security Review|Security-Review]]).
* Roles:

| Role | May |
|------|-----|
| `viewer` | See dashboard, runs, item counts, sources |
| `operator` | Trigger runs, create replacements, release held runs, download report XML |
| `admin` | Sources and tokens, users, settings |

* Predefined user groups `Administrators` (all roles), `Operators` (`viewer`, `operator`), `Viewers`.

## Consequences

* A leaked token only affects its own source and can be revoked without touching the others.
* The source must exist before the AP starts sending; until then the AP's items fail with 401 and stay `pending` on the AP side (phoss AP retries depend on [[Upstream Tasks|Upstream-Tasks]] U6).
* Alternative "one token for all, source registry by first contact" was rejected because of the spoofing risk above; HMAC-signed requests were discussed (Q1) but would need a change of the client.
