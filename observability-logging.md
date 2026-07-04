# Observability & Logging

## Stack

- **Traces**: OpenTelemetry SDK Node (`@opentelemetry/sdk-node`) with HTTP, NestJS, Prisma, and Pino auto-instrumentations. Exporter URL: `${OTEL_EXPORTER_OTLP_ENDPOINT}/v1/traces`.
- **Metrics**: OTel SDK metrics exported via `PeriodicExportingMetricReader` (15 s interval) to OTLP. Exporter URL: `${OTEL_EXPORTER_OTLP_ENDPOINT}/v1/metrics`.
- **Logs**: `pino` with structured JSON output. `@opentelemetry/instrumentation-pino` does two things at once: (1) injects `trace_id` and `span_id` **top-level** in every log record, and (2) bridges every log emission to the OTel Logs API via `BatchLogRecordProcessor` → `OTLPLogExporter` to `${OTEL_EXPORTER_OTLP_ENDPOINT}/v1/logs`. No explicit pino transport is required — the auto-bridge is enabled by default in `@opentelemetry/instrumentation-pino@^0.64`.
- **Transport**: OTLP/HTTP protobuf push to OTel Collector → Prometheus (metrics) + Loki (logs) + Tempo (traces) + Grafana (dashboards). Grafana Cloud only speaks HTTP/protobuf on `https://otlp-gateway-*.grafana.net/otlp`; gRPC exporters are not compatible.
- **Path appending**: when the OTLP exporters receive `url` via the constructor, they use the URL as-is and do NOT auto-append `/v1/{signal}`. The auto-append only fires when the URL comes from `OTEL_EXPORTER_OTLP_ENDPOINT` directly. Append the three signal paths explicitly in `tracing.ts`.
- **`dotenv` is loaded inside `apps/api/src/tracing.ts` BEFORE any `process.env` read.** Tracing runs before NestJS's ConfigModule, so in local dev the SDK would otherwise see `undefined` and silently fall back to `http://localhost:4318`. In staging/prod the env vars come from the platform — dotenv finds no `.env` and the platform-injected values win, so the import is safe in both environments.

## Canonical redact list

The authoritative list lives in `core/observability/services/logger.service.ts` (`REDACT_PATHS` constant). Every field in this list MUST be present in three places simultaneously:

1. `REDACT_PATHS` in `logger.service.ts`
2. The test `logger.service.spec.ts` (a test case per field)
3. The project's observability rule file (a table like the one below)

All masking renders as `***` (pino `censor: '***'`).

### Baseline fields to redact

| Path | Why |
|---|---|
| `req.headers.authorization` | Bearer token |
| `req.headers.cookie` | Contains `refreshToken` httpOnly cookie |
| `req.headers["set-cookie"]` | Response header variant |
| `req.headers["x-api-key"]` | Service-to-service shared secret (BFF → API) |
| `req.body.password` / `req.body.currentPassword` / `req.body.newPassword` | Credentials |
| `req.body.refresh_token` / `req.body.refreshToken` | Refresh token (both casings) |
| `req.body.access_token` / `req.body.accessToken` | Access token (both casings) |
| `res.headers["set-cookie"]` | Cookie set on login/refresh response |
| `res.body.access_token` / `res.body.refresh_token` | Tokens in login response |
| Array-item secrets (e.g. `req.body.users[*].password`) | Per-item secrets in batch payloads |

### Extending the list

When a PR adds a new field to the API that carries a secret (token, password, PII, key), the PR author must **in the same commit**:

1. Add the path to `REDACT_PATHS` in `logger.service.ts`.
2. Add a test case in `logger.service.spec.ts` asserting the field is redacted.
3. Add a row to the project's redact table.

Failure to update all three constitutes a security regression — reviewers should treat it as a blocker.

## Module layout

```
apps/api/src/core/observability/
├── observability.module.ts        # @Global() — no need to import in each feature module
├── interceptors/
│   ├── http-metrics.interceptor.ts    # records http_request_duration_seconds per route
│   └── http-logging.interceptor.ts    # logs one structured record per request (PII masked)
├── services/
│   ├── metrics.service.ts         # typed counter/histogram methods
│   ├── logger.service.ts          # pino with redact list + logHttp()
│   ├── pii-masker.service.ts      # recursive PII masking by key
│   └── prisma metrics/slow-query services as needed
└── models/
    ├── domain-metric.model.ts     # attribute types for counters/histograms
    └── http-log.model.ts          # HttpLogRecord shape logged per request
```

(Each service has its sibling `.spec.ts`, per `unit-tests.md`.)

## HTTP request logging & PII masking

Every inbound request is logged once by `HttpLoggingInterceptor` (global `APP_INTERCEPTOR`) via `LoggerService.logHttp`. The record shape is `HttpLogRecord`:

```
{ req: { method, url, route, body }, res: { statusCode, body }, durationMs }
```

`route` (`request.route.path`, e.g. `/admin/users`) is a top-level field, so logs are queryable per endpoint in Loki (`| json | route="/health"`), and carry the same `trace_id` as the matching span.

**Two independent masking layers run on every logged body:**

1. **PII masking — `PiiMaskerService`.** Recursively walks `req.body` / `res.body` at any depth (including arrays) and masks values by KEY:
   - `name`-like keys → first name only: `"Maria Silva"` → `"Maria ****"`
   - `email`-like keys (`/e-?mail/`) → provider only: `"a@gmail.com"` → `"****@gmail.com"`
   - `phone`-like keys (`phone`, `mobile`, `whatsapp`, plus local-language variants — e.g. pt-BR: `telefone`, `celular`; same for `name`-like: `nome`, `full_name`) → last 4 only: `"5521999991234"` → `"*********1234"`

   The masker never descends into `Date`/class instances (would erase them). It does **not** mask secrets — that is layer 2.

2. **Secret masking — recursive key matcher + pino `redact` (`REDACT_PATHS`, fixed paths) as backstop.** Any key matching `/(password|senha|token|secret|authorization|api[_-]?key|credential)/i` is fully masked to `***` at **any depth/key** — so a token at an un-enumerated path (`req.body.data.session.idToken`, a new `csrf_token`, …) is caught recursively, not only the fixed `REDACT_PATHS` entries. The fixed list remains as defense-in-depth and covers headers.

When you add a request/response field that carries a **new kind of PII** (a contact handle, document number, address, …), extend `PiiMaskerService` (key matcher + mask method + spec case). For **secrets**, the recursive key matcher already covers anything token/password/key-shaped — no change needed unless the key uses an unusual word, in which case widen the matcher (and add a spec case). The fixed `REDACT_PATHS` only needs a new entry for a secret carried in a **header**. Free-text fields that may embed PII (`bio`, `notes`) are logged as-is by default — mask them explicitly if that changes.

## Domain metrics

Maintain a per-project table of domain metrics: metric name, type (Counter / Histogram / ObservableGauge), labels, and call site. Baseline set every project should have:

| Metric | Type | Labels | Call site |
|---|---|---|---|
| `http_request_duration_seconds` | Histogram | `{ route, method, status_code }` | `HttpMetricsInterceptor` — global `APP_INTERCEPTOR` |
| `<entity>_created_total` | Counter | domain-relevant labels (e.g. `{ status }`) | The owning service's `create` — after the repository `create` returns |
| `prisma_query_duration_ms` | Histogram | `{ model, operation }` | Prisma `$on('query')` registrar — every query |
| `prisma_slow_queries_total` | Counter | `{ model, operation }` | Same registrar — queries exceeding `SLOW_QUERY_THRESHOLD_MS` |

### Adding a new domain counter

When a new entity is created and needs a counter:

1. Add a `record<Entity>Created(attrs)` method to `MetricsService`.
2. Add the attribute type to `domain-metric.model.ts`.
3. Inject `MetricsService` into the target service's constructor.
4. Call `this.metricsService.record<Entity>Created(...)` after the repository `create` returns.
5. Add a spec case in `metrics.service.spec.ts`.
6. Add a row to the project's metrics table.

## Dev workflow

1. Start the app stack: `docker compose up -d`
2. Start the observability stack: `docker compose -f docker-compose.observability.yml up -d`
3. Start the API: `npm run dev`
4. Open Grafana at `http://localhost:3000` (no login required in dev mode).
5. Explore → Tempo for traces, Loki for logs, Prometheus for metrics.

## Environment variables

| Variable | Default | Description |
|---|---|---|
| `OTEL_EXPORTER_OTLP_ENDPOINT` | `http://localhost:4318` | Collector HTTP/protobuf endpoint — `:4318` local, Grafana Cloud URL in staging/prod |
| `OTEL_EXPORTER_OTLP_HEADERS` | (empty) | Required for Grafana Cloud: `Authorization=Basic <base64>` |
| `OTEL_SERVICE_NAME` | the API package name | Service name visible in Grafana |
| `OTEL_SERVICE_VERSION` | `0.0.0` | Service version label |
| `LOG_LEVEL` | `info` | Pino log level |
| `NODE_ENV` | `development` | Controls pino-pretty transport (dev only) |

## Database observability (postgres_exporter + pg_stat_statements)

`postgres_exporter` runs as a Docker service in the observability compose file, scraped by the OTel Collector's `prometheusreceiver` into the same `prometheusremotewrite` sink as SDK metrics. No `/metrics` endpoint on the API — push-only pattern preserved.

Enable `pg_stat_statements` in local dev Postgres via `shared_preload_libraries=pg_stat_statements` + an init script. For managed Postgres (e.g. Supabase): enable via the dashboard's Extensions panel.

### Recommended Grafana community dashboards

| Dashboard | Grafana ID | Coverage |
|---|---|---|
| PostgreSQL Database (pganalyze) | 9628 | Table/index stats, cache hit ratio, autovacuum |
| PostgreSQL Exporter | 19891 | Connection pool, slow queries, pg_stat_statements |

To import: Grafana → Dashboards → Import → enter ID → select Prometheus datasource.

### Recommended alert rules (Prometheus)

| Alert | Expression | Severity |
|---|---|---|
| High active queries | `prisma_client_queries_active > 20` | warning |
| Connection pool exhaustion | `prisma_client_queries_wait > 5` | critical |
| Slow query rate | `rate(prisma_slow_queries_total[5m]) > 0.5` | warning |
| High DB connections | `pg_stat_activity_count > 80` | warning |
| Cache hit ratio degraded | `pg_stat_bgwriter_buffers_backend_ratio > 0.1` | warning |

## process.env exception

`apps/api/src/tracing.ts` and `logger.service.ts` may read `process.env` directly — they initialize before NestJS DI/ConfigModule exists. This is an intentional, documented exception to the `EnvService` rule.

## Checklist for PRs touching observability

- [ ] New sensitive field → update `REDACT_PATHS`, add test, add row to the redact table
- [ ] New domain entity created → add counter, attribute type, call site, spec, row in the metrics table
- [ ] `tracing.ts` modified → confirm `sdk.start()` remains the last call in the file
- [ ] `ObservabilityModule` remains the first import in `AppModule` (before `PrismaModule`)
- [ ] `import './tracing'` remains the first import in `main.ts`
