# Metrics Documentation

## Overview

Jussi exposes Prometheus metrics on the same HTTP server as the JSON-RPC API:

- **Endpoint**: `http://<host>:<port>/metrics` (port defaults to `9000`; path configurable via `JUSSI_PROMETHEUS_PATH`)
- **Format**: Prometheus text exposition format
- **Access control**: Restricted to localhost by default (`JUSSI_PROMETHEUS_LOCALHOST_ONLY=true`). To allow scraping from a Prometheus container or monitoring host, set `JUSSI_PROMETHEUS_LOCALHOST_ONLY=false` and configure `JUSSI_PROMETHEUS_ALLOWED_IPS` (see [Configuration Guide](CONFIGURATION.md#prometheus-prometheus)).

In the included Docker Compose demo (`docker-compose.yml`), Prometheus automatically scrapes `jussi:9000/metrics` every 10 seconds, evaluates alert rules from `monitoring/alerts.yml`, and feeds the pre-provisioned **Jussi Overview** Grafana dashboard (`monitoring/grafana/dashboards/jussi-overview.json`).

## Live Recorded Metrics

Build dashboards and alert rules exclusively on the metrics below — these are actively recorded on the request, upstream, and startup paths.

### Request Metrics

#### `jussi_requests_total`
- **Type**: Counter
- **Labels**: `namespace`, `method`, `status` (`success`, `error`, `workaround_*`)
- **Description**: Total JSON-RPC requests processed by the request processor.

#### `jussi_batch_size`
- **Type**: Histogram
- **Buckets**: `1, 5, 10, 25, 50, 100`
- **Description**: Distribution of item counts in incoming JSON-RPC batch requests.

### Cache Metrics

#### `jussi_cache_operations_total`
- **Type**: Counter
- **Labels**: `operation` (`get`, `set`), `result` (`hit`, `miss`, `success`, `skipped`)
- **Description**: Total processor-level cache lookups and stores.
- **Note**: Single-request hits served early by the middleware cache layer bypass this counter; processor-level hits (including translated requests and batches) are counted here.

### Upstream Metrics

#### `jussi_upstream_requests_total`
- **Type**: Counter
- **Labels**: `upstream` (`scheme://host`), `protocol` (`http`)
- **Description**: Total requests dialed to each upstream backend.

#### `jussi_upstream_request_duration_seconds`
- **Type**: Histogram
- **Labels**: `upstream`, `protocol`
- **Buckets**: Default Prometheus buckets (`0.005`s to `10`s)
- **Description**: End-to-end latency of upstream HTTP calls in seconds.

#### `jussi_upstream_errors_total`
- **Type**: Counter
- **Labels**: `upstream`, `protocol`, `error_type`
- **Description**: Total failed upstream calls by error category.

### Circuit Breaker Metrics

See [Circuit Breaker Observability](circuit-breaker-observability.md) for dashboard design and operational runbooks.

#### `jussi_upstream_circuit_state`
- **Type**: Gauge
- **Labels**: `upstream` (`scheme://host`)
- **Values**: `0` = closed, `1` = open, `2` = half-open
- **Description**: Current circuit breaker state per upstream backend.

#### `jussi_upstream_circuit_rejects_total`
- **Type**: Counter
- **Labels**: `upstream` (`scheme://host`)
- **Description**: Total upstream calls rejected locally because the circuit breaker was open or half-open without a probe slot.

### Build Metadata Metric

#### `jussi_build_info`
- **Type**: Gauge (always `1`; labels carry the metadata)
- **Labels**: `commit` (`SOURCE_COMMIT`), `tag` (`DOCKER_TAG`)
- **Example**: `jussi_build_info{commit="723504a",tag="next-723504a"} 1`
- **Description**: Build metadata of the running binary, exported once at startup.

`/health` and `/` report the same `source_commit` and `docker_tag` values (accepted risk — see [Configuration Guide — Version Exposure](CONFIGURATION.md#version-exposure)). `jussi_build_info` enables time-series queries and deploy annotations in Grafana.

### Standard Go & Process Metrics

Because Jussi uses the default Prometheus registry, standard `go_*` (goroutines, GC pauses, heap allocation) and `process_*` (CPU, RSS memory, open FDs) metrics are exported automatically alongside `jussi_*`.

## Reserved / Unwired Metrics

The following metrics are declared in `internal/telemetry/metrics.go` for historical or future use, but are **not currently incremented at runtime** (they stay at `0`). Do not build dashboards or alerts on them:

- `jussi_request_duration_seconds` (use `jussi_upstream_request_duration_seconds` instead)
- `jussi_request_errors_total` (use `jussi_requests_total{status="error"}` and `jussi_upstream_errors_total` instead)
- `jussi_cache_hit_ratio` (compute from `jussi_cache_operations_total` instead — see PromQL below)
- `jussi_cache_operation_duration_seconds`
- `jussi_websocket_pool_size`, `jussi_websocket_pool_active`, `jussi_websocket_pool_idle` (WebSocket upstreams are currently disabled)

## Useful PromQL Queries

### Request Rate by Namespace and Status
```promql
sum by (namespace, status) (rate(jussi_requests_total[5m]))
```

### Top 10 Methods by Request Rate
```promql
topk(10, sum by (namespace, method) (rate(jussi_requests_total[5m])))
```

### Processor Cache Hit Ratio
```promql
sum(rate(jussi_cache_operations_total{operation="get",result="hit"}[5m]))
  / clamp_min(sum(rate(jussi_cache_operations_total{operation="get"}[5m])), 1e-9)
```

### Upstream Latency (p95 / p99)
```promql
histogram_quantile(
  0.99,
  sum by (le, upstream) (rate(jussi_upstream_request_duration_seconds_bucket[5m]))
)
```

### Upstream Error Ratio
```promql
sum by (upstream) (rate(jussi_upstream_errors_total[5m]))
  / clamp_min(sum by (upstream) (rate(jussi_upstream_requests_total[5m])), 1e-9)
```

### Circuit Breaker Reject Rate
```promql
sum by (upstream) (rate(jussi_upstream_circuit_rejects_total[5m]))
```

### Running Build Fingerprint Across Instances
```promql
jussi_build_info
```

## Recommended Alert Rules

Ready-to-use alert rules are shipped in [`monitoring/alerts.yml`](../monitoring/alerts.yml) and automatically loaded by the Docker Compose Prometheus service:

| Alert | Severity | Condition | Meaning |
|---|---|---|---|
| `JussiDown` | `critical` | `up{job="jussi"} == 0` for `1m` | Prometheus cannot scrape Jussi |
| `JussiCircuitOpen` | `critical` | `max by (instance, upstream) (jussi_upstream_circuit_state) == 1` for `1m` | Jussi is actively refusing traffic to an upstream |
| `JussiCircuitRejects` | `warning` | `increase(jussi_upstream_circuit_rejects_total[5m]) > 0` | User-facing requests were rejected by a tripped breaker |
| `JussiUpstreamErrorRatioHigh` | `warning` | Upstream 5m error ratio `> 20%` for `10m` | Early warning before the 50% breaker trip threshold |
| `JussiUpstreamLatencyP99High` | `warning` | Upstream p99 latency `> 3s` for `10m` | Upstream saturation before failures spike |
