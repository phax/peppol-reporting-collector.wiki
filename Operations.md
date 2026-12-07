# Operations

How to run the collector: Docker image, health checks, several instances, sizing and data retention. The keys are described on [[Configuration]].

## Docker image

The `Dockerfile` in the repository packages the executable jar of a **released** version, downloaded from the GitHub release; a local build never ends up in the image.

```
docker build --build-arg VERSION=<version> -t peppol-reporting-collector .
docker run -p 8080:8080 \
  -e PEPPOL_COLLECTOR_SEATID=POP000123 -e PEPPOL_COLLECTOR_COUNTRYCODE=AT \
  -e PEPPOL_COLLECTOR_JDBC_URL=jdbc:postgresql://db:5432/peppol-collector \
  -e PEPPOL_COLLECTOR_JDBC_USER=peppol -e PEPPOL_COLLECTOR_JDBC_PASSWORD=<secret> \
  -e PEPPOL_COLLECTOR_SENDING_PHOSS_AP_URL=https://ap.example.org -e PEPPOL_COLLECTOR_SENDING_PHOSS_AP_TOKEN=<secret> \
  -v collector-data:/var/peppol-reporting-collector/data \
  peppol-reporting-collector
```

| Item | Value |
|------|-------|
| Port | `8080` |
| Volume `/var/peppol-reporting-collector/data` | ph-oton data: UI users, roles, audit (`global.datapath`). The items, runs and reports are in the database |
| Directory `/ext` | Runtime extensions and additional JDBC drivers (`LOADER_PATH`, [[Runtime Extensions\|Runtime-Extensions]]) |
| User | Runs as any non-root UID (directories group owned by GID 0) |
| `HEALTHCHECK` | `GET /ping` |

Configuration comes from environment variables (dots become underscores, upper case), system properties or an `application.properties`; secrets are never logged.

## Production settings

| Setting | Why |
|---------|-----|
| `global.production=true` and `peppol.collector.admin.initial-password` | In production mode the collector refuses to start while the predefined administrator has the default password. The Docker image does not set production mode (owner decision, [[Open Questions\|Open-Questions]] Q42); set it in the deployment |
| `peppol.collector.jdbc.password`, `peppol.collector.sending.phoss-ap.token` | The shipped `application.properties` only has development values |
| HTTPS in front of the collector, `peppol.collector.security.hsts.enabled=true` | Logins, tokens and reports must not travel in clear text |
| `server.servlet.session.cookie.secure=true` | Behind a TLS-terminating proxy the servlet container does not know that the request was HTTPS |
| `server.forward-headers-strategy=native` | Takes scheme and client address from the proxy headers - only if no client can reach the collector directly, otherwise clients could forge them |
| An `https://` URL for the `phoss-ap` profile | The API token of the AP is sent with every request; a non-HTTPS URL is logged as a warning |

Failed logins are delayed: each consecutive failure of a user (or of a client address, for unknown users) waits one second longer. The review of slice 1 is on [[Security Review|Security-Review]].

## Health checks

| Path | Meaning | Answer |
|------|---------|--------|
| `/ping` | Liveness: the process answers | HTTP 200 `pong` |
| `/ready` | Readiness: the database answers, the sending profile is initialised, the user and audit data of ph-oton are usable | HTTP 200 `{"ready":true}` or HTTP 503 `{"ready":false}`; no reason is disclosed |

Both need no login and are never cached. `/ready` runs under a time limit (`peppol.collector.ready.timeout`, default 2 seconds). The sending Access Point is deliberately not part of it: items are accepted while the AP is down, and a failed hand-over is retried and shown on the dashboard.
Use `/ping` for the container `HEALTHCHECK` and a Kubernetes `livenessProbe`, `/ready` for the `readinessProbe` - a liveness probe on `/ready` would restart the container in a loop while the database is down.

```yaml
livenessProbe:
  httpGet: { path: /ping, port: 8080 }
readinessProbe:
  httpGet: { path: /ready, port: 8080 }
```

## Several instances (HA)

All instances use the same database; there is no leader ([[ADR 0010\|ADR-0010-Reporting-Runs-and-HA]]).
* Every instance runs the monthly trigger, the worker loop and the retention job. The runs are claimed with a lease in the database, so each step runs on one instance at a time; an instance that dies hands its runs over when the lease (`peppol.collector.worker.lease`, 10 minutes) expires.
* `peppol.collector.worker.enabled=false` keeps an instance out of the worker loop, e.g. an instance that only serves the ingest API.
* The ph-oton data (UI users, roles, audit) is kept in the data volume of each instance; users created on one instance do not exist on the others.
* `peppol.collector.instance-id` names the instance in the run view ("held by instance"); the default is the host name with a random suffix.

## Sizing

The reports are built in memory from the items of one month, with the accumulators of peppol-reporting (measured in [peppol-reporting](https://github.com/phax/peppol-reporting#sizing-guidance), [[Upstream Tasks\|Upstream-Tasks]] U13):

| Items per month | Distinct end users | EUSR heap | TSR heap | TSR XML size |
|-----------------|--------------------|-----------|----------|--------------|
| 100 000 | 10 000 | 4 MB | 2 MB | 10 MB |
| 1 000 000 | 100 000 | 28 MB | 5 MB | 25 MB |
| 10 000 000 | 1 000 000 | 328 MB | 8 MB | 37 MB |

* The EUSR needs about 350 bytes heap per distinct end user. The TSR XML is also held in memory as a string while it is validated, stored and handed over.
* The image starts the JVM with `-XX:MaxRAMPercentage=80` of the container memory.
* The `phoss-ap` profile waits up to 2 minutes for the AP (`peppol.collector.sending.phoss-ap.http.timeout.response`); this must stay below the lease.

## Data retention

* Items of a period are deleted `peppol.collector.retention.item-months` (default 13) months after both reports of the period were handed over, by a job that runs every hour on every instance ([[ADR 0006\|ADR-0006-Item-Storage]]). A period whose reports were never handed over, or that has a generation in progress, keeps its items. `0` switches the deletion off.
* Reports and sending reports are never deleted.
* Back up the database and the data volume; the database holds everything that is needed to rebuild or resend a report.
