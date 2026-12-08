# malevolent-shrine

This repository is a manifest set for [Shrine](https://github.com/CarlosHPlata/shrine). It holds no application code, only `shrine/v1` YAML manifests that the `shrine` CLI turns into containers, networks and gateway routes.

This guide shows how to add your own team, resources and applications.

> The [manifest schema reference](https://carloshplata.github.io/shrine/reference/manifest-schema/) is the source of truth for every field. Check it before you rely on a field that this guide does not show.

## Layout

```
.
├── teams/                     # One Team manifest per team
│   └── infra.yml
├── appDefinitions/            # One folder per team
│   └── infra/                 #   that team's Resources and Applications
│       └── kafka.yml
└── traefik/                   # The gateway: the URLs exposed through Traefik
    ├── traefik.yml            #   static config (entrypoints, access log, logs)
    └── dynamic/
        ├── tls.yml            #   tailnet certificate
        └── <team>-<app>.yml   #   one route file per exposed application
```

| Path | What goes there |
|------|-----------------|
| [`teams/`](teams/) | `Team` manifests. A team is a namespace with quotas. The file name matches the team's `metadata.name`. |
| [`appDefinitions/<team>/`](appDefinitions/) | The team's `Resource` (databases, storage, other dependencies) and `Application` (deployable containers) manifests. One file per manifest, named after its `metadata.name`. |
| [`traefik/`](traefik/) | The gateway configuration. The route files in `traefik/dynamic/` list the hosts and paths at which each application is reachable. |

## Adding your own manifests

### 1. Create a team

Add `teams/<team>.yml`:

```yaml
apiVersion: shrine/v1
kind: Team
metadata:
  name: my-team
spec:
  displayName: "My Team"
  contact: "you@example.com"
  quotas:
    maxApps: 3            # 0 or omitted = unlimited
    maxResources: 1
    allowedResourceTypes: # omitted = any type
      - postgres
```

Every Resource and Application you add must name this team in `metadata.owner`. Keep the quotas in line with what you add: a deploy that exceeds `maxApps`, `maxResources` or `allowedResourceTypes` is rejected.

### 2. Add resources (optional)

A Resource is a dependency container such as Postgres or Redis. Put it in `appDefinitions/<team>/<name>.yml`:

```yaml
apiVersion: shrine/v1
kind: Resource
metadata:
  name: my-db
  owner: my-team
spec:
  type: postgres
  version: "16"
  port: 5432
  env:                      # config for the resource's own container
    - name: POSTGRES_DB
      value: app
    - name: POSTGRES_PASSWORD
      generated: true
  outputs:                  # what other manifests are allowed to read
    - name: host
    - name: port
    - name: url
      template: "postgres://postgres:{{.POSTGRES_PASSWORD}}@{{.host}}:{{.port}}/{{.POSTGRES_DB}}"
  volumes:
    - name: data
      mountPath: /var/lib/postgresql/data
```

- `spec.env` is private to the resource's container. Only names listed under `spec.outputs` can be read by other manifests.
- `spec.port` is required when you export `port`.
- `spec.version` is required unless `imagePullPolicy: Pinned`.

### 3. Add applications

Put each Application in `appDefinitions/<team>/<name>.yml`:

```yaml
apiVersion: shrine/v1
kind: Application
metadata:
  name: my-api
  owner: my-team
spec:
  image: ghcr.io/me/my-api:1.0.0
  port: 8080
  replicas: 1
  env:
    - name: DATABASE_URL
      valueFrom: resource.my-db.url        # an output of a Resource
    - name: API_KEY
      valueFrom: vault:my-project/prod/API_KEY
    - name: LOG_LEVEL
      value: info
  routing:
    domain: my-api.my-team.internal
    pathPrefix: /api
  networking:
    exposeToPlatform: true                 # required for a gateway route
```

Each `env` entry sets exactly one of `value`, `valueFrom`, `template` or (Resources only) `generated`.

### Wiring manifests together

| Need | Use |
|------|-----|
| A Resource's exported value | `valueFrom: resource.<name>.<output>` |
| Another Application's address | `valueFrom: application.<name>.host` / `.port` |
| A value built from other env vars | `template: "http://{{.CART_HOST}}:{{.CART_PORT}}"` |
| A secret | `valueFrom: vault:<project>/<environment>/<secret-name>` (see the [secrets vault guide](https://carloshplata.github.io/shrine/guides/secrets-vault/)) |
| Start order without reading any value | `spec.dependencies: [{kind, name, owner}]` |

A `valueFrom` also makes Shrine deploy the target first. Two manifests that read from each other form a cycle, which Shrine rejects. To avoid one, build the address from the container's host name instead of a `valueFrom`: a container's host is `<team>.<name>`, so `template: "http://{{.team}}.orders:3000"` reaches the `orders` app of the same team.

Never commit plaintext secrets. Use `vault:` references or `generated: true`.

## Exposing an application through the gateway

Traefik is the gateway. An application gets a route when it has **both** a `spec.routing.domain` and `spec.networking.exposeToPlatform: true`. On deploy, Shrine writes `traefik/dynamic/<team>-<app>.yml`.

To serve the application on more than one host or path, add `routing.aliases`:

```yaml
routing:
  domain: my-api.my-team.internal
  aliases:
    # Reachable from the tailnet over HTTPS, under a path
    - host: apps.tail9a6ddb.ts.net
      pathPrefix: /my-api
      stripPrefix: true    # default when pathPrefix is set
      tls: true
    # The gateway's name on the platform network, for in-cluster callers
    - host: platform.traefik
      pathPrefix: /my-api
      stripPrefix: false
```

The hosts in use today:

| Host | Reached from |
|------|--------------|
| `<app>.<team>.internal` (the `domain`) | The local network / internal DNS |
| `apps.tail9a6ddb.ts.net` with `tls: true` | The tailnet, over HTTPS, using the certificate in [`traefik/dynamic/tls.yml`](traefik/dynamic/tls.yml) |
| `platform.traefik` | Other containers on the platform network |

If you only need another app to reach your container directly, without a public route, set `exposeToPlatform: true` and leave out `routing`.

### Route files and generated output

- Don't edit `traefik/dynamic/<team>-<app>.yml` to change a route. Change the Application manifest instead.
- Shrine writes a route file once and keeps it on later deploys. After you change `routing`, delete the app's route file and run `shrine deploy` to regenerate it. Commit the regenerated file.
- `traefik/traefik.yml` and `traefik/dynamic/tls.yml` are maintained by hand. Traefik reads `traefik.yml` only at startup, so run `docker restart platform.traefik` after you edit it.
- `traefik/certs/` and a few platform-owned route files are ignored by git (see [`.gitignore`](.gitignore)).

## Deploying

Register teams first, then deploy:

```bash
shrine apply teams --path .
shrine deploy --dry-run --path .   # preview the changes
shrine deploy --path .
```

To deploy a single team, run `shrine deploy team <team>`. To remove a team's containers, run `shrine teardown <team>`. Teardown leaves the team's route files in `traefik/dynamic/`, so delete those yourself.

## Observability

[`observability/`](observability/) runs Alloy, Tempo, Loki, Prometheus and Grafana with docker compose, outside Shrine, because they need config files bind-mounted and Shrine volumes are named volumes only. Grafana is at `https://apps.tail9a6ddb.ts.net/grafana` (route: [`traefik/dynamic/observability-grafana.yml`](traefik/dynamic/observability-grafana.yml), hand-written).

```bash
cd observability
cp .env.example .env      # GRAFANA_ADMIN_PASSWORD, from Infisical ops/prod/GRAFANA_ADMIN_PASSWORD
docker compose up -d
```

What is collected:

| Signal | Source | Stored in |
|--------|--------|-----------|
| Traces | Traefik starts a trace for every request and forwards the W3C `traceparent` header to your app | Tempo (72 h) |
| Logs | stdout/stderr of every container, labelled `container` and `team`. Traefik access-log lines (`"TraceId"`) and app JSON log lines with a `"trace_id"` field link to the trace | Loki (7 d) |
| Metrics | Traefik (per router and service), the host, the Kafka broker (topic offsets, consumer-group lag) and the stack itself | Prometheus (15 d / 2 GB) |

### Dashboards

Dashboards are code: each JSON file under [`observability/grafana/provisioning/dashboards/`](observability/grafana/provisioning/dashboards/) is loaded read-only, in a Grafana folder named after its subfolder (your team). Edit the JSON and Grafana picks it up within a minute; changes made in the UI cannot be saved, so build a panel in the UI, then **Export → Export as JSON** and paste it into the file.

| Dashboard | File |
|-----------|------|
| Booking (sap-atitos) | [`sap-atitos/booking.json`](observability/grafana/provisioning/dashboards/sap-atitos/booking.json) |
| Event Management (aura) | [`aura/event-management.json`](observability/grafana/provisioning/dashboards/aura/event-management.json): HTTP RED, publish job & outbox/Kafka propagation, Venue Service & Postgres dependencies, rejections, process resources, logs |
| Kafka events (infra) | [`infra/kafka.json`](observability/grafana/provisioning/dashboards/infra/kafka.json): events published per topic, consumer groups and lag, publish/process spans, logs |
| Payment Service (ninjava) | [`ninjava/payment-service.json`](observability/grafana/provisioning/dashboards/ninjava/payment-service.json): HTTP RED with exemplars, Traefik vs app latency, DB pool, event loop, heap/GC, 429s; payments by result, transitions, declines, volume, Stripe latency/retries/circuit breaker, webhooks, idempotency, PENDING payments; logs |

### Alerts

Grafana alert rules are code too: each file under [`observability/grafana/provisioning/alerting/`](observability/grafana/provisioning/alerting/) is loaded when Grafana starts (`docker restart observability.grafana` after a change) and can't be edited in the UI.

| Rules | File |
|-------|------|
| auth-service (ninjava) | [`auth-service-alerts.yml`](observability/grafana/provisioning/alerting/auth-service-alerts.yml), generated in the TicketDSaster-Auth repo, don't edit by hand |
| payment-service (ninjava) | [`payment-service-alerts.yml`](observability/grafana/provisioning/alerting/payment-service-alerts.yml): latency, 5xx, DB pool, 429s, Stripe circuit, webhook signatures, stuck PENDING, decline spikes. Maintained here; the response to each alert is in TicketDSaster-Payment's `docs/operations/runbook.md` |

There is no contact point yet: rules show and fire under **Alerting → Alert rules** but notify nobody.

### Connecting your application

Logs and Traefik's traces need nothing from you. **Your app's own spans and metrics** go to the Alloy collector over OTLP:

| Address | Protocol |
|---------|----------|
| `http://observability.alloy:4318` | OTLP/HTTP (protobuf or JSON) |
| `http://observability.alloy:4317` | OTLP/gRPC |

Alloy is only reachable on the `shrine.platform` network, and only over plain `http://` (no TLS). Alloy then sends traces to Tempo, metrics to Prometheus and logs to Loki.

**1. Wire the manifest.** Set the standard OpenTelemetry variables and put the app on the platform network:

```yaml
spec:
  env:
    - name: OTEL_EXPORTER_OTLP_ENDPOINT
      value: http://observability.alloy:4318
    - name: OTEL_EXPORTER_OTLP_PROTOCOL     # match the port: http/protobuf for 4318, grpc for 4317
      value: http/protobuf
    - name: OTEL_SERVICE_NAME               # the name you search for in Grafana
      value: my-api
    - name: OTEL_RESOURCE_ATTRIBUTES        # optional, helps filter by team
      value: service.namespace=<team>,deployment.environment=production
  networking:
    exposeToPlatform: true                  # required to reach observability.alloy
```

Set `OTEL_EXPORTER_OTLP_PROTOCOL` explicitly. SDK defaults differ: .NET and Java default to `grpc`, and gRPC sent to 4318 fails. [`appDefinitions/sap-atitos/booking.yml`](appDefinitions/sap-atitos/booking.yml) and [`appDefinitions/aura/event-management.yml`](appDefinitions/aura/event-management.yml) are working examples.

**2. Add the SDK to your code.** The variables only configure an exporter. If the image doesn't include and start an OpenTelemetry SDK, they are silently ignored. Install the SDK, the OTLP exporter and the HTTP server/client instrumentation for your language. For example, in .NET:

```csharp
builder.Services.AddOpenTelemetry()
    .WithTracing(t => t
        .AddAspNetCoreInstrumentation()   // continues Traefik's trace from the traceparent header
        .AddHttpClientInstrumentation()   // propagates it to the services you call
        .AddOtlpExporter())               // reads the OTEL_* variables
    .WithMetrics(m => m
        .AddAspNetCoreInstrumentation()
        .AddOtlpExporter());
```

Other languages: the Java agent (`-javaagent:opentelemetry-javaagent.jar`), `@opentelemetry/auto-instrumentations-node` for Node.js, and `opentelemetry-instrument` for Python all read the same variables.

Gotchas:
- **Don't set the endpoint in code.** If the endpoint comes from `OTEL_EXPORTER_OTLP_ENDPOINT`, the SDK appends `/v1/traces` and `/v1/metrics` itself. If you set it in code (e.g. `options.Endpoint`), it usually doesn't, so you must give the full URL.
- **Don't export logs over OTLP.** Alloy already sends every container's stdout/stderr to Loki, so OTLP logs would arrive twice. Log to the console instead.
- **The incoming request must be instrumented** (server instrumentation above). Otherwise your spans start a new trace instead of joining the one Traefik started.

**3. Check that it works.** Redeploy, send a request through the gateway, then open Grafana:

- **Traces:** Explore → Tempo → Search, filter `service.name = my-api`. Your spans should sit under Traefik's span for the same request.
- **Logs:** Explore → Loki, `{container="<team>.<app>"}` or `{team="<team>"}`.
- **Metrics:** Explore → Prometheus, look for metrics with `job="<service.namespace>/my-api"` (or `job="my-api"` without a namespace).

If nothing shows up after a request:

```bash
docker inspect <team>.<app> --format '{{range .Config.Env}}{{println .}}{{end}}' | grep OTEL   # variables deployed?
docker network inspect shrine.platform --format '{{range .Containers}}{{.Name}} {{end}}'      # app on the platform network?
docker logs <team>.<app> 2>&1 | grep -i -E 'otlp|opentelemetry|export'                        # exporter errors?
docker logs observability.alloy 2>&1 | tail -50                                               # collector errors?
```

No exporter errors and no spans usually means the SDK isn't set up in the code (step 2).

## Checklist for a new team

- [ ] `teams/<team>.yml` with quotas that cover everything you add
- [ ] `appDefinitions/<team>/` with one file per Resource and Application
- [ ] Each manifest has `metadata.owner: <team>`
- [ ] Each `valueFrom: resource.<name>.<key>` points at a key listed in that resource's `outputs`
- [ ] Secrets use `vault:` or `generated: true`, never plaintext
- [ ] Exposed apps have `routing.domain` and `networking.exposeToPlatform: true`
- [ ] Apps that send traces/metrics set `OTEL_EXPORTER_OTLP_ENDPOINT`, `OTEL_EXPORTER_OTLP_PROTOCOL` and `OTEL_SERVICE_NAME` (see [Connecting your application](#connecting-your-application))
- [ ] `shrine deploy --dry-run` passes, and the new `traefik/dynamic/<team>-*.yml` files are committed
