# Jussi Deployment Guide

## Overview

Jussi is a JSON-RPC 2.0 caching reverse proxy written in Go for Steem API nodes (`steemd`, `appbase`, `hivemind`, and custom namespaces).

Compared to the legacy Python implementation, the Go rewrite includes built-in **OpenTelemetry distributed tracing** (OTLP/HTTP) and **Prometheus metrics** (including per-upstream circuit breaker states). Because observability is first-class in this version, this guide starts with a self-contained **Docker Compose reference stack** that runs Jussi alongside Redis, Jaeger, Prometheus, and Grafana so you can launch everything with one command and adapt it to your own infrastructure.

You can also run Jussi in **minimal mode** with telemetry disabled, or connect it to an existing observability stack.

## Architecture of the Reference Stack

```
                   ┌───────────────────────────────────────────┐
JSON-RPC Client ──▶│  jussi (:9000)                            │──HTTP──▶ Steem Upstreams
                   │    ├── POST /        (JSON-RPC 2.0)       │          (steemd / hivemind / ...)
                   │    ├── GET  /health  (health & breakers)  │
                   │    └── GET  /metrics (Prometheus, gated)  │
                   └───────┬──────────────────────────┬────────┘
                           │                          │ OTLP/HTTP (:4318)
                           ▼                          ▼
                     redis (:6379)             jaeger (:16686 UI)
                    (internal only)
                                                      ▲
                   prometheus (:19090 UI)             │
                     └── scrapes jussi:9000/metrics   │
                                                      │
                   grafana (:3000 UI) ────────────────┘
                     └── pre-provisioned Prometheus + Jaeger datasources
                         and "Jussi Overview" dashboard
```

## Quick Start: Full Stack with Docker Compose (Recommended Demo)

### Prerequisites

- Docker Engine 20.10+ with Docker Compose v2 (`docker compose`)
- Network access from the container to your upstream Steem node(s)

### 1. Clone and review upstream configuration

```bash
git clone https://github.com/steemit/jussi.git
cd jussi
```

By default, `docker-compose.yml` mounts `./DEV_config.json` to `/app/config.json` inside the container. Edit `DEV_config.json` (or copy it to your own file and update the volume mount in `docker-compose.yml`) to point the `upstreams` URLs at your own Steem nodes (`steemd`, `appbase`, `hivemind`, etc.). See [Configuration Guide](CONFIGURATION.md) for the full upstream schema.

> **Using a prebuilt image:** `docker-compose.yml` builds from the local `Dockerfile` by default. To pull the published Docker Hub image instead, comment out `build:` in `docker-compose.yml` and uncomment `image: steemit/jussi:next`.

### 2. Start the stack

```bash
docker compose up -d
```

This starts five services on a shared internal Docker network (`jussi-network`):

| Service | Container Port | Host Port | Purpose |
|---|---|---|---|
| `jussi` | `9000` | `9000` | JSON-RPC proxy (`POST /`), health (`GET /health`), metrics (`GET /metrics`) |
| `redis` | `6379` | *(not published)* | Shared response cache (internal network only) |
| `jaeger` | `4318`, `16686` | `127.0.0.1:16686` | OTLP/HTTP trace collector + Jaeger UI |
| `prometheus` | `9090` | `127.0.0.1:19090` | Metrics scraper + alert rules (`monitoring/alerts.yml`) |
| `grafana` | `3000` | `127.0.0.1:3000` | Pre-provisioned dashboards & trace exploration |

All observability UIs (Jaeger, Prometheus, Grafana) are bound to `127.0.0.1` by default so they are not accidentally exposed to the public internet.

### 3. Verify the deployment

**Check Jussi health:**

```bash
curl -s http://localhost:9000/health | jq .
```

Expected response:

```json
{
  "circuit_states": {},
  "datetime": "2026-12-02T00:00:00Z",
  "docker_tag": "latest",
  "jussi_num": 0,
  "source_commit": "unknown",
  "status": "OK"
}
```

**Send a test JSON-RPC request:**

```bash
curl -s -X POST http://localhost:9000/ \
  -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1,"method":"condenser_api.get_dynamic_global_properties","params":[]}' | jq .
```

**Verify telemetry & metrics:**

1. **Prometheus metrics** (accessible from localhost and the Docker bridge network):
   ```bash
   curl -s http://localhost:9000/metrics | grep '^jussi_'
   ```
2. **Prometheus UI**: open `http://localhost:19090/targets` and confirm the `jussi` job (`jussi:9000/metrics`) is `UP`. Alert rules from `monitoring/alerts.yml` appear under **Alerts**.
3. **Jaeger UI**: open `http://localhost:16686`, select service `jussi`, and click **Find Traces** to inspect request spans (`jussi.request` -> `jussi.process_request` -> `jussi.cache.lookup` / `jussi.upstream.http` / `jussi.cache.store`).
4. **Grafana UI**: open `http://localhost:3000` (default credentials `admin` / `admin`; override via `GRAFANA_ADMIN_USER` and `GRAFANA_ADMIN_PASSWORD` environment variables). Open **Dashboards -> Jussi -> Jussi Overview** for live request rate, cache hit ratio, upstream p50/p95/p99 latency, upstream error ratio, and circuit breaker states.

### 4. Stop the stack

```bash
# Stop containers (preserve Redis/Prometheus/Grafana volumes)
docker compose down

# Stop and remove volumes
docker compose down -v
```

## Minimal Deployment (Without Telemetry Stack)

If you do not want to run Jaeger, Prometheus, or Grafana, you can disable both telemetry exporters with environment variables. Jussi will also fall back to its built-in in-memory cache if Redis is not configured.

### Option A: Jussi + Redis only via Docker Compose

```bash
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
docker compose up -d jussi redis
```

Or edit `docker-compose.yml` to set `JUSSI_TELEMETRY_ENABLED=false` and `JUSSI_PROMETHEUS_ENABLED=false`, and remove the `jaeger`, `prometheus`, and `grafana` services.

### Option B: Standalone Docker container (in-memory cache, no telemetry)

```bash
docker run -d \
  --name jussi \
  -p 9000:9000 \
  -v "$(pwd)/DEV_config_minimal.json:/app/config.json:ro" \
  -e JUSSI_SERVER_PORT=9000 \
  -e JUSSI_UPSTREAM_CONFIG_FILE=/app/config.json \
  -e JUSSI_TELEMETRY_ENABLED=false \
  -e JUSSI_PROMETHEUS_ENABLED=false \
  steemit/jussi:next
```

### Option C: Native Go binary

Requires Go 1.27.3+ (matching `go.mod`).

```bash
go build -o bin/jussi ./cmd/jussi

JUSSI_UPSTREAM_CONFIG_FILE=./DEV_config_minimal.json \
JUSSI_SERVER_PORT=9000 \
JUSSI_TELEMETRY_ENABLED=false \
JUSSI_PROMETHEUS_ENABLED=false \
./bin/jussi
```

## Connecting to an Existing Observability Stack

If you already operate an OpenTelemetry collector, Jaeger, OpenObserve, Grafana Tempo, or a central Prometheus server, run only `jussi` (and optionally `redis`) and point the environment variables at your existing stack.

### Traces (OTLP/HTTP)

Jussi exports traces over **OTLP/HTTP** (`otlptracehttp`).

| Variable | Example | Notes |
|---|---|---|
| `JUSSI_TELEMETRY_ENABLED` | `true` | Set `false` to disable tracing completely |
| `JUSSI_TELEMETRY_SERVICE_NAME` | `jussi` | Service name shown in traces |
| `JUSSI_TELEMETRY_OTLP_ENDPOINT` | `http://otel-collector:4318` | Supports `host:port`, `http://...`, or `https://...` (TLS enabled automatically for `https://`) |
| `JUSSI_TELEMETRY_OTLP_PATH` | `/api/default/v1/traces` | Optional custom path for backends like OpenObserve (defaults to `/v1/traces`) |
| `JUSSI_TELEMETRY_OTLP_HEADERS` | `Authorization=Basic <base64>` | Optional comma-separated `Key=Value` headers for authenticated collectors |
| `JUSSI_TELEMETRY_RESOURCE_ATTRIBUTES` | `deployment.environment=production` | Optional extra resource attributes |

### Prometheus Scraping

Jussi serves Prometheus metrics on the **same HTTP port** as the JSON-RPC API (`JUSSI_SERVER_PORT`, default `9000`) at `JUSSI_PROMETHEUS_PATH` (default `/metrics`).

By default, `JUSSI_PROMETHEUS_LOCALHOST_ONLY=true` restricts `/metrics` to loopback (`127.0.0.1` / `::1`). When scraping from another host or container:

```bash
JUSSI_PROMETHEUS_ENABLED=true
JUSSI_PROMETHEUS_LOCALHOST_ONLY=false
JUSSI_PROMETHEUS_ALLOWED_IPS=127.0.0.1/32,10.0.10.0/24
```

**Important security notes:**

- When `JUSSI_PROMETHEUS_LOCALHOST_ONLY=false` and `JUSSI_PROMETHEUS_ALLOWED_IPS` is empty, **no application-level IP filter is mounted** — anyone who can reach the port can scrape `/metrics`. Always set `JUSSI_PROMETHEUS_ALLOWED_IPS` to your Prometheus server IP/CIDR and/or restrict access at the reverse proxy or firewall level.
- If Jussi sits behind a reverse proxy or load balancer, set `JUSSI_SERVER_TRUSTED_PROXIES` to the proxy's CIDR (e.g. `10.0.0.0/16`) so client IP extraction honors `X-Forwarded-For` from the proxy only, and block `/metrics` at the public edge proxy.

See [Metrics Documentation](METRICS.md) and [Circuit Breaker Observability](circuit-breaker-observability.md) for the full list of live metrics, PromQL queries, and alert rules.

## Production Hardening Checklist

### Reverse Proxy and TLS

Run Jussi behind a reverse proxy or load balancer (such as Nginx, Caddy, HAProxy, or a cloud ALB) that handles TLS termination and public rate limiting:

- Forward `POST /`, `GET /`, and `GET /health` to Jussi (`:9000`).
- **Deny public access to `/metrics`** at the edge proxy.
- Configure your proxy's upstream read timeout to at least **35 seconds** to match Jussi's HTTP `WriteTimeout` (35s) and synchronous transaction broadcast timeout floor (30s).
- Set `JUSSI_SERVER_TRUSTED_PROXIES` to your proxy/LB CIDR so `ClientIP` is resolved accurately.

### Health Checks

- **Path**: `GET /health` (or `GET /`)
- **HTTP status**: Always returns `200 OK` while the process is alive, even if an upstream circuit breaker is open. Load balancers will not thrash healthy Jussi instances during an upstream outage.
- **Degradation visibility**: Monitor `circuit_states`, `circuit_degraded`, and `circuit_worst_state` in `/health` (which use configured upstream aliases, never raw backend hostnames), or alert on `jussi_upstream_circuit_state` in Prometheus.

### Caching and Horizontal Scaling

- **Single instance**: In-memory cache works out of the box if no Redis URL is configured.
- **Multiple instances**: Point all Jussi instances at a shared Redis instance or cluster via `JUSSI_CACHE_REDIS_URL`. When Redis is reachable at startup, Jussi uses Redis exclusively (in-memory tier is disabled to prevent TTL drift). If Redis is unreachable at startup, Jussi logs a warning and falls back to process-local in-memory caching.
- **Never expose Redis publicly**: Keep Redis on an internal/private network with no public port binding.

### Circuit Breaker and Timeouts

Jussi includes a per-upstream circuit breaker enabled by default (30s sliding window, 50% failure rate threshold, minimum 20 samples, 10s open duration with 25% jitter).

- Tune via `JUSSI_UPSTREAM_CIRCUIT_*` environment variables (see [Configuration Guide](CONFIGURATION.md#upstream-settings-and-circuit-breaker-upstream)).
- Emergency kill switch: set `JUSSI_UPSTREAM_CIRCUIT_ENABLED=false` to bypass breaker rejection while keeping metrics active.
- Unlike legacy Python Jussi, a timeout value of `0` in upstream config does **not** mean infinite: reads fall back to 15s and broadcast methods enforce a 30s minimum floor.

### Logging

- Set `JUSSI_LOGGING_FORMAT=json` and `JUSSI_LOGGING_LEVEL=info` in production.
- Logs write to `stdout` / `stderr` and can be collected by any container log driver (Docker journald/json-file, Fluent Bit, Vector, Promtail/Loki, etc.).

### Sizing Guidelines

| Profile | CPU | Memory | Notes |
|---|---|---|---|
| Local / Demo (full compose stack) | 2 vCPU | 2 GB | Includes Jussi + Redis + Jaeger + Prometheus + Grafana |
| Single Jussi + Redis (low/medium traffic) | 2 vCPU | 1–2 GB | Size Redis memory to your cache working set |
| High traffic (multi-instance) | 4+ vCPU / instance | 2–4 GB / instance | Scale Jussi horizontally behind an LB with shared Redis |

## Troubleshooting

### Prometheus target `jussi` shows `403 Forbidden`

`JUSSI_PROMETHEUS_LOCALHOST_ONLY` defaults to `true`. When Prometheus runs in another container or on another host, set:

```bash
JUSSI_PROMETHEUS_LOCALHOST_ONLY=false
JUSSI_PROMETHEUS_ALLOWED_IPS=127.0.0.1/32,10.0.0.0/8,172.16.0.0/12,192.168.0.0/16
```

### No traces appear in Jaeger

1. Confirm `JUSSI_TELEMETRY_ENABLED=true`.
2. Confirm `JUSSI_TELEMETRY_OTLP_ENDPOINT` points to the OTLP **HTTP** port (`4318`, e.g. `http://jaeger:4318`), not the legacy Jaeger thrift port (`14268`) or OTLP gRPC port (`4317`).
3. Confirm `COLLECTOR_OTLP_ENABLED=true` on the Jaeger container.
4. Send at least one `POST /` JSON-RPC request and wait a few seconds for the OTel batch exporter to flush.

### Startup error: `steemd upstream is required`

Jussi validates that at least one upstream entry named `steemd` with valid URL(s) exists in the upstream config file (`JUSSI_UPSTREAM_CONFIG_FILE`). Check that your JSON file is mounted at the expected path and contains a `steemd` entry under `upstreams`.

### Jussi falls back to in-memory cache

Check startup logs for `Failed to connect to Redis, falling back to memory cache`. Verify `JUSSI_CACHE_REDIS_URL` (e.g. `redis://redis:6379`) and container network reachability.

### Broadcast requests timing out

Synchronous broadcast methods (`broadcast_transaction_synchronous`, etc.) have a minimum upstream timeout floor of 30s, and Jussi's HTTP `WriteTimeout` is 35s. Ensure any reverse proxy in front of Jussi has a read/proxy timeout of at least 35s.
