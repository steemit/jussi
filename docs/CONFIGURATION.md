# Jussi Configuration Guide

## Overview

Jussi loads its configuration from three layers, where later sources override earlier ones:

1. **Built-in defaults** (`internal/config/config.go`)
2. **JSON configuration file** — path set by `JUSSI_UPSTREAM_CONFIG_FILE` (default: `DEV_config.json`)
3. **Environment variables** — explicit `JUSSI_*` overrides (highest priority)

The same JSON file holds both application settings (`server`, `cache`, `logging`, `telemetry`, `prometheus`, `limits`, `upstream`) and the `upstreams` routing table.

> **Important:** Environment variables are bound explicitly rather than via automatic underscore-to-dot conversion. Only the documented `JUSSI_*` variables below are honored.

## Complete Configuration File Example

```json
{
  "server": {
    "host": "0.0.0.0",
    "port": 9000,
    "workers": 0,
    "tcp_backlog": 1024,
    "batch_size_limit": 50,
    "max_body_size": 4194304,
    "trusted_proxies": []
  },
  "cache": {
    "memory": {
      "max_size": 100000
    },
    "redis": {
      "address": "redis:6379",
      "password": "",
      "db": 0,
      "pool_size": 10,
      "read_timeout": 3,
      "write_timeout": 3,
      "dial_timeout": 5
    }
  },
  "logging": {
    "level": "info",
    "format": "json",
    "output": "stdout",
    "include_caller": false,
    "timestamp_format": "rfc3339"
  },
  "telemetry": {
    "enabled": true,
    "service_name": "jussi",
    "otlp_endpoint": "http://jaeger:4318",
    "otlp_path": "",
    "otlp_headers": {},
    "resource_attributes": ""
  },
  "prometheus": {
    "enabled": true,
    "path": "/metrics",
    "localhost_only": true,
    "allowed_ips": []
  },
  "upstream": {
    "test_urls": true,
    "circuit": {
      "enabled": true,
      "window_seconds": 30,
      "failure_rate": 0.5,
      "min_samples": 20,
      "open_duration_seconds": 10,
      "jitter_fraction": 0.25
    }
  },
  "limits": {
    "account_history_limit": 100,
    "accounts_blacklist": [],
    "custom_json_size_limit": 8192
  },
  "upstreams": [
    {
      "name": "steemd",
      "translate_to_appbase": true,
      "urls": [
        ["steemd", "https://api.steemit.com"]
      ],
      "ttls": [
        ["steemd", 3],
        ["steemd.login_api", -1],
        ["steemd.network_broadcast_api", -1],
        ["steemd.database_api.get_block", -2]
      ],
      "timeouts": [
        ["steemd", 5],
        ["steemd.network_broadcast_api", 30]
      ]
    },
    {
      "name": "appbase",
      "urls": [
        ["appbase", "https://api.steemit.com"]
      ],
      "ttls": [
        ["appbase", -2],
        ["appbase.block_api", -2],
        ["appbase.database_api", 1]
      ],
      "timeouts": [
        ["appbase", 3],
        ["appbase.condenser_api.broadcast_transaction_synchronous", 30]
      ]
    }
  ]
}
```

## Configuration Sections

### Server (`server`)

Controls HTTP listener settings and request guards.

| JSON Field | Type | Default | Env Variable | Description |
|---|---|---|---|---|
| `host` | string | `"0.0.0.0"` | `JUSSI_SERVER_HOST` | Bind address |
| `port` | int | `9000` | `JUSSI_SERVER_PORT` | Listen port for JSON-RPC, `/health`, and `/metrics` |
| `workers` | int | `0` | `JUSSI_SERVER_WORKERS` | Worker hint (`0` = CPU count) |
| `tcp_backlog` | int | `100` | `JUSSI_SERVER_TCP_BACKLOG` | TCP listen backlog |
| `batch_size_limit` | int | `50` | `JUSSI_JSONRPC_BATCH_SIZE_LIMIT` | Maximum items allowed in a single JSON-RPC batch |
| `max_body_size` | int | `4194304` | `JUSSI_SERVER_MAX_BODY_SIZE` | Maximum HTTP request body size in bytes (default 4 MiB) |
| `trusted_proxies` | []string | `[]` | `JUSSI_SERVER_TRUSTED_PROXIES` | Comma-separated trusted proxy CIDRs/IPs for `X-Forwarded-For`. Empty = trust no proxy (`ClientIP` uses the socket address) |

HTTP server timeouts are fixed in the runtime (`ReadTimeout: 10s`, `WriteTimeout: 35s`, `IdleTimeout: 120s`) so synchronous broadcasts (30s floor) are never clipped prematurely.

### Logging (`logging`)

Controls structured application logging.

| JSON Field | Type | Default | Env Variable | Description |
|---|---|---|---|---|
| `level` | string | `"INFO"` | `JUSSI_LOGGING_LEVEL` | `debug`, `info`, `warn`, `error` (case-insensitive) |
| `format` | string | `"json"` | `JUSSI_LOGGING_FORMAT` | `json` or `text` |
| `output` | string | `"stdout"` | `JUSSI_LOGGING_OUTPUT` | `stdout`, `stderr`, or a file path |
| `include_caller` | bool | `false` | `JUSSI_LOGGING_INCLUDE_CALLER` | Include source file and line in log entries |
| `timestamp_format` | string | `"rfc3339"` | `JUSSI_LOGGING_TIMESTAMP_FORMAT` | Timestamp format |

### Telemetry (`telemetry`)

Controls OpenTelemetry distributed tracing via **OTLP/HTTP** (`otlptracehttp`).

| JSON Field | Type | Default | Env Variable | Description |
|---|---|---|---|---|
| `enabled` | bool | `true` | `JUSSI_TELEMETRY_ENABLED` | Enable or disable OpenTelemetry tracing |
| `service_name` | string | `"jussi"` | `JUSSI_TELEMETRY_SERVICE_NAME` | Service name attached to spans |
| `otlp_endpoint` | string | `"http://localhost:4317"` | `JUSSI_TELEMETRY_OTLP_ENDPOINT` | OTLP HTTP collector endpoint (e.g. `http://jaeger:4318`, `https://collector.example.com:4318`). `https://` enables TLS automatically; otherwise insecure HTTP is used |
| `otlp_path` | string | `""` | `JUSSI_TELEMETRY_OTLP_PATH` | Optional custom URL path (e.g. `/api/default/v1/traces` for OpenObserve). Defaults to `/v1/traces` |
| `otlp_headers` | map | `{}` | `JUSSI_TELEMETRY_OTLP_HEADERS` | Comma-separated `Key=Value` HTTP headers (e.g. `Authorization=Basic ...`) |
| `traces_endpoint` | string | `""` | `JUSSI_TELEMETRY_TRACES_ENDPOINT` | Optional validated traces endpoint URL |
| `resource_attributes` | string | `""` | `JUSSI_TELEMETRY_RESOURCE_ATTRIBUTES` | Additional OpenTelemetry resource attributes |

> **Note on default port:** The hardcoded default `http://localhost:4317` is a legacy fallback; because Jussi uses the OTLP **HTTP** exporter (`otlptracehttp`), always point `JUSSI_TELEMETRY_OTLP_ENDPOINT` at your collector's OTLP/HTTP port (typically **`4318`**) when tracing is enabled.

To disable tracing completely:

```bash
JUSSI_TELEMETRY_ENABLED=false
```

### Prometheus (`prometheus`)

Metrics are served on the **same HTTP port** as the JSON-RPC API (`server.port`). There is no separate metrics port.

| JSON Field | Type | Default | Env Variable | Description |
|---|---|---|---|---|
| `enabled` | bool | `true` | `JUSSI_PROMETHEUS_ENABLED` | Enable or disable the metrics endpoint |
| `path` | string | `"/metrics"` | `JUSSI_PROMETHEUS_PATH` | HTTP path for Prometheus scraping |
| `localhost_only` | bool | `true` | `JUSSI_PROMETHEUS_LOCALHOST_ONLY` | Restrict `/metrics` to loopback (`127.0.0.1` / `::1`) |
| `allowed_ips` | []string | `[]` | `JUSSI_PROMETHEUS_ALLOWED_IPS` | Comma-separated allowed IPs/CIDRs (consulted only when `localhost_only` is `false`). **Empty means no application-level IP restriction** |

To disable Prometheus metrics completely:

```bash
JUSSI_PROMETHEUS_ENABLED=false
```

### Cache (`cache`)

Jussi supports a **Redis** tier and a process-local **in-memory** fallback tier:

- When Redis is configured (via `JUSSI_CACHE_REDIS_URL` or `cache.redis.address`) and reachable at startup, Jussi uses **Redis only** and disables the in-memory tier to prevent TTL drift between tiers.
- When Redis is not configured or unreachable at startup, Jussi logs a warning and falls back to the **in-memory** cache.

| JSON Field | Type | Default | Env Variable | Description |
|---|---|---|---|---|
| `redis_url` | string | `""` | `JUSSI_CACHE_REDIS_URL` | Direct Redis URL (e.g. `redis://redis:6379` or `redis://:pass@host:6379/0`). Overrides discrete `cache.redis.*` fields |
| `memory.max_size` | int | `100000` | — | Maximum entries in the in-memory fallback cache |
| `redis.address` | string | `""` | — | Redis `host:port` (used if `JUSSI_CACHE_REDIS_URL` is unset) |
| `redis.password` | string | `""` | — | Redis password |
| `redis.db` | int | `0` | — | Redis database index |
| `redis.pool_size` | int | `10` | `JUSSI_CACHE_REDIS_POOL_SIZE` | Redis connection pool size |
| `redis.read_timeout` | int | `3` | — | Redis read timeout in seconds |
| `redis.write_timeout` | int | `3` | — | Redis write timeout in seconds |
| `redis.dial_timeout` | int | `5` | — | Redis dial timeout in seconds |

Additional cache environment variable:

- `JUSSI_CACHE_KEY_PREFIX` (default: `jussi.`) — key prefix used for temporary sub-request cache entries.

> **Unwired legacy fields:** `cache.enabled`, `cache.read_timeout`, `cache.test_before_add`, `cache.read_replica_urls`, and `cache.redis.compression` are accepted by the config loader for backward compatibility but currently have no effect. To skip caching for specific methods, set their TTL to `-1` in `upstreams`.

### Upstream Settings and Circuit Breaker (`upstream`)

| JSON Field | Type | Default | Env Variable | Description |
|---|---|---|---|---|
| `test_urls` | bool | `true` | `JUSSI_TEST_UPSTREAM_URLS` | Validate upstream URL reachability at startup (logs warnings on failure, does not block startup) |
| `circuit.enabled` | bool | `true` | `JUSSI_UPSTREAM_CIRCUIT_ENABLED` | Enable per-upstream circuit breaker enforcement (`false` acts as a kill switch; metrics still record) |
| `circuit.window_seconds` | int | `30` | `JUSSI_UPSTREAM_CIRCUIT_WINDOW_SECONDS` | Sliding failure-rate window in seconds |
| `circuit.failure_rate` | float | `0.5` | `JUSSI_UPSTREAM_CIRCUIT_FAILURE_RATE` | Failure ratio (`0`–`1`) that trips the breaker |
| `circuit.min_samples` | int | `20` | `JUSSI_UPSTREAM_CIRCUIT_MIN_SAMPLES` | Minimum requests in window before evaluating failure rate |
| `circuit.open_duration_seconds` | int | `10` | `JUSSI_UPSTREAM_CIRCUIT_OPEN_DURATION_SECONDS` | Duration the breaker stays open before admitting a half-open probe |
| `circuit.jitter_fraction` | float | `0.25` | `JUSSI_UPSTREAM_CIRCUIT_JITTER_FRACTION` | Random extra open-time fraction (`0.25` = up to +25%) to desynchronize probes across instances |

> **Note:** WebSocket upstream pools (`upstream.websocket_enabled` / `ws://` upstreams) are currently disabled in the Go runtime. Use `http://` or `https://` upstream URLs.

### Limits (`limits`)

| JSON Field | Type | Default | Env Variable | Description |
|---|---|---|---|---|
| `account_history_limit` | int | `100` | `JUSSI_LIMITS_ACCOUNT_HISTORY_LIMIT` | Maximum `limit` parameter allowed on `get_account_history` requests |
| `accounts_blacklist` | []string | `[]` | — | Accounts blocked from broadcasting transactions (configured in the JSON file's `limits` object) |
| `custom_json_size_limit` | int | `0` (disabled) | — | Maximum byte length for `custom_json` operation payloads in broadcast transactions (configured in the JSON file's `limits` object) |

### Upstream Routing Table (`upstreams`)

The `upstreams` array defines namespaces, routing URLs, cache TTLs, and per-URN timeouts. The file path is set by `JUSSI_UPSTREAM_CONFIG_FILE` (default: `DEV_config.json`).

**Required:** At least one upstream entry with `"name": "steemd"` and at least one valid URL must be present, or startup validation will fail.

#### Upstream Entry Fields

| Field | Type | Required | Description |
|---|---|---|---|
| `name` | string | Yes | Namespace identifier (e.g. `steemd`, `appbase`, `hive`) and base alias shown in `/health` |
| `translate_to_appbase` | bool | No | Rewrite legacy positional Steem RPC calls to `condenser_api.*` before routing and caching (default `false`). Never rewrites requests that already use named (JSON object) params |
| `urls` | `[prefix, url][]` | Yes | Longest-prefix routing rules mapping URN prefixes to HTTP/HTTPS backend URLs |
| `ttls` | `[prefix, ttl][]` | No | Longest-prefix cache TTL rules |
| `timeouts` | `[prefix, seconds][]` | No | Longest-prefix upstream timeout rules |

#### Longest-Prefix Routing & Fallback

Every JSON-RPC request is parsed into a URN (`namespace.api.method` + optional `.params=<json>`). Jussi looks up URL, TTL, and timeout using **longest-prefix matching** on the dot-split URN:

1. Exact method + params prefix (e.g. `steemd.database_api.get_state.params=['/trending']`)
2. Method or API prefix (e.g. `appbase.block_api`, `appbase.database_api.get_block`)
3. Namespace prefix (e.g. `appbase`, `steemd`)
4. Fallback: if a namespace is not explicitly configured, Jussi falls back to `appbase`, then `steemd`.

> **Translation note:** When `translate_to_appbase` is `true`, legacy positional calls are rewritten to `appbase.condenser_api.<method>` **before** router and cache lookup. Put TTL and timeout overrides for translated traffic under `appbase` rather than `steemd`.

#### TTL Values

| Value | Meaning |
|---|---|
| `> 0` | Cache for `N` seconds |
| `0` | Cache forever (no expiration) |
| `-1` | Never cache (skips lookup and store) |
| `-2` | Cache for **3 seconds** only if the response contains a block number `<= last_irreversible_block_num`; otherwise do not cache |

#### Timeout Values

| Value | Meaning |
|---|---|
| `> 0` | Upstream request timeout in seconds |
| `0` | Uses the bounded default (**15s** for reads; **30s minimum floor** for broadcast methods). Unlike legacy Python Jussi, `0` never means infinite |

## Build Metadata Environment Variables

Injected at Docker build time (via `ARG SOURCE_COMMIT` and `ARG DOCKER_TAG`):

- `SOURCE_COMMIT` — Git commit hash reported on `/`, `/health`, and `jussi_build_info` (defaults to `"unknown"`)
- `DOCKER_TAG` — Docker tag reported on `/`, `/health`, and `jussi_build_info` (defaults to `"unknown"`)

## Security Best Practices

### Trusted Proxies & Metrics Access

1. Keep `server.trusted_proxies` empty unless Jussi is deployed behind a reverse proxy or load balancer — trusting arbitrary proxies allows spoofed `X-Forwarded-For` headers to bypass `/metrics` IP allowlists.
2. Keep `prometheus.localhost_only: true`, or set `prometheus.localhost_only: false` together with an explicit `prometheus.allowed_ips` list (and block `/metrics` at your public reverse proxy).
3. Never publish Redis port `6379` to public interfaces.

### Version Exposure

`/` and `/health` report the image's `source_commit` and `docker_tag` as-is. This is an accepted decision, not an oversight: Jussi is open source, the tag is already public in the image registry and CI logs, the values are static strings baked into the binary (never request-derived), and operators rely on them to confirm which build a node is running after a deploy. The same values are exported on `/metrics` as `jussi_build_info{commit,tag}` for dashboards — keep `/metrics` behind `localhost_only` or an explicit `JUSSI_PROMETHEUS_ALLOWED_IPS` allowlist. What must never leak from public endpoints is deployment topology: circuit breaker states on `/health` stay aliased by configured upstream name and backend hostnames never appear.
