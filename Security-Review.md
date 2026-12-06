# Security Review

Review of slice 1 in phase 8 (2026-12-07), by reading the code of the collector and of the ph-oton, ph-commons, ph-web and httpclient5 versions it uses. Findings and how they were handled:

| # | Severity | Finding | Resolution |
|---|----------|---------|------------|
| H1 | High | The ph-oton stub servlets `/userUpload` and `/user/*` were registered without login: anybody could upload files (100 MB per request) and have them served from the collector's origin - an SVG with a script is stored XSS that can act with the session of a logged-in administrator | Fixed: the stub servlets for user upload, user stream and go are not registered (`PhotonServletConfiguration.DISABLED_STUB_SERVLETS`), tested |
| M1 | Medium | No delay after failed logins; the per-IP throttle trusts `X-Forwarded-For`; the predefined administrator has a default password, refused only in production mode | Fixed: every consecutive failed login waits one second longer; the throttle uses the transport address (U19). The default password stays refused only with `global.production=true` ([[Operations]]) |
| M2 | Medium | The `phoss-ap` profile followed redirects with the `X-Token` header, also to another host or to HTTP | Fixed: redirects are not followed; a non-HTTPS URL is logged as a warning |
| M3 | Medium | `/cspreporting` reads request bodies without a size limit and logs them | Fixed: the servlet is not registered - the CSP sends no report URI (U18) |
| M4 | Medium | Every `/ready` request started a thread and a database query (new code of phase 8) | Fixed: at most one check at a time, on one thread; the result is reused for one second |
| L1 | Low | The CSRF nonce comes from `ThreadLocalRandom` | Upstream (U17) |
| L2 | Low | Viewers saw report XML and sending report; [[ADR 0005\|ADR-0005-Authentication]] gives them to operators | Fixed: shown to operators only |
| L3 | Low | Session cookie without `SameSite`; `Secure` missing behind a TLS-terminating proxy | Fixed: `SameSite=Lax`, cookie-only session tracking; `Secure` and the forwarding headers are production settings ([[Operations]]) |
| L4 | Low | `/ajax/*` (Ajax functions of ph-oton pages, e.g. statistics) was reachable without login | Fixed: behind the login filter, tested |
| L5 | Low | An anonymous request to `/public/*` creates a session (CSRF nonce of the CSP) | Accepted: sessions expire after 60 minutes |
| L6 | Low | The responses of the phoss AP were read into memory without a limit | Fixed: at most 10 million characters |
| L7 | Low | Item IDs and the envelope source ID of a source were logged with line breaks (log injection) | Fixed: control characters are replaced |
| - | Info | Application pages could be cached | Fixed: `Cache-Control: no-store` on all application pages |
| - | Info | `application.properties` contains the development database password `peppol` and the relative data path `generated/` | Development values; production sets them by environment ([[Operations]]) |
| - | Info | The TOTP second factor of [[ADR 0005\|ADR-0005-Authentication]] is not implemented | Open, see [[Implementation Plan\|Implementation-Plan]] backlog |

Checked and found fine: authorisation of every UI action (direct GET / POST of a lower role falls back to the list), CSRF nonce on every state-changing form and query, session ID regenerated at login, source tokens (32 bytes from `VerySecureRandom`, SHA-256 hash stored, constant-time comparison, never logged), ingest checks and limits, SQL only with prepared statements, HTML escaping of every user or remote value, CSP and security headers, TLS of outbound HTTP, `/ping` and `/ready` disclose nothing.
