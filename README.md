# Jussi

A high-performance JSON-RPC 2.0 caching reverse proxy written in Go for Steem blockchain API nodes.

## Key Features

- **Namespace & longest-prefix routing**: Route JSON-RPC methods across multiple upstream services (`steemd`, `appbase`, `hivemind`, etc.) with automatic fallback and optional legacy-to-appbase translation.
- **Caching**: Shared Redis cache with automatic in-memory fallback and per-URN TTL policies (including irreversible-block-aware caching).
- **Upstream resilience**: Per-URN timeouts with a 30s broadcast safety floor, bounded retries on idempotent reads, and per-upstream circuit breakers.
- **Built-in observability**: OpenTelemetry distributed tracing (OTLP/HTTP), Prometheus metrics (`/metrics`), and alias-safe health reporting (`/health`).

## Quick Start

Start Jussi together with Redis and the full local observability demo stack (Jaeger + Prometheus + Grafana):

```bash
docker compose up -d
curl -s http://localhost:9000/health
```

To run Jussi without the telemetry stack or to build from source, see the [Deployment Guide](docs/DEPLOYMENT.md).

## Documentation

| Document | Description |
|---|---|
| [Deployment Guide](docs/DEPLOYMENT.md) | Community Docker Compose demo (Jussi + Redis + Jaeger + Prometheus + Grafana), minimal mode, external observability, and production hardening |
| [Configuration Guide](docs/CONFIGURATION.md) | Configuration layering, JSON schema, all `JUSSI_*` environment variables, routing, TTLs, timeouts, and circuit breaker tuning |
| [Metrics Reference](docs/METRICS.md) | Live Prometheus metrics, PromQL queries, and alert rules |
| [Circuit Breaker Observability](docs/circuit-breaker-observability.md) | Circuit breaker signals, `/health` upstream aliases, dashboards, and runbook |
| [Changelog](docs/CHANGELOG.md) | Release history and notable changes |
| [AI-Driver Architecture Reference](docs/AI-driver/README.md) | Internal architecture, invariants, per-module guides, and known pitfalls for contributors and AI agents |

## License

MIT License (see repository license metadata).
