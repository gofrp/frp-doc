---
title: "Monitoring"
weight: 20
---

frp provides in-memory monitoring for the frps Dashboard and a dedicated `metricsServer` listener for health checks, Prometheus metrics, and optional profiling.

## Memory Monitoring

Monitoring data stored in memory is primarily used for Dashboard display. When the Dashboard feature (`webServer`) is enabled in frps configuration, memory monitoring is enabled by default.

Please note that monitoring data in memory will be cleared after each process restart, or retained for 7 days.

Starting in v0.73.0, streaming proxies (`tcp`, `http`, `https`, `stcp`, `sudp`, `tcpmux`) report traffic metrics incrementally during active I/O (at most once every 5 seconds on read/write activity by default, with a final flush on close; pending bytes on an idle open connection wait until subsequent I/O or close) to both Dashboard memory monitoring and Prometheus metrics instead of waiting until disconnect. Packet-based `udp` proxies flush traffic metrics in batches (every 1 second or 64 KiB, with a final flush when the work connection closes).

## Metrics Server (Recommended)

*Added in v0.72.0*

Both `frps` and `frpc` support a separate `metricsServer` listener for health checks, Prometheus metrics, and optional profiling without enabling or exposing the Dashboard or Admin API. It is disabled by default (`metricsServer.port = 0`) and binds to `127.0.0.1` unless configured otherwise.

Configure a dedicated listener in `frps.toml` (or `frpc.toml`):

```toml
metricsServer.addr = "127.0.0.1"
metricsServer.port = 7501
metricsServer.user = "monitor"
metricsServer.password = "change-me"
# Optional TLS, independent of webServer:
# metricsServer.tls.certFile = "metrics.crt"
# metricsServer.tls.keyFile = "metrics.key"
# Profiling is disabled unless explicitly enabled:
# metricsServer.pprofEnable = true
```

- **`/healthz`**: Returns an empty HTTP 200 response without authentication. It checks that the HTTP server is responding; it does not indicate whether `frpc` is connected to `frps` or whether proxies are ready.
- **`/metrics`**:
  - On `frps`, setting `metricsServer.port` automatically enables both Go runtime and frps business Prometheus metrics on `/metrics`, even when `webServer` is disabled and `enablePrometheus` is unset. Starting in v0.73.0, per-proxy time series (`frp_server_proxy_counts_detailed`, `frp_server_connection_counts`, `frp_server_traffic_in`, `frp_server_traffic_out`) for offline proxies with no active connections are cleaned up after 30 minutes offline (checked every 1 minute).
  - On `frpc`, setting `metricsServer.port` serves Go runtime metrics on `/metrics`, with no proxy, traffic, or client data.
- **`/debug/pprof/`**: Disabled by default. Set `metricsServer.pprofEnable = true` to expose profiling endpoints on this listener (`/debug/pprof/cmdline` is excluded).
- **Authentication and TLS**: Credentials and TLS on `metricsServer` are independent of `webServer`. When `user` and `password` are configured, both `/metrics` and profiling endpoints require HTTP Basic Auth, while `/healthz` remains anonymous.

## Legacy `webServer` Endpoints (Deprecated)

The `/healthz`, `/metrics`, and pprof endpoints on `webServer`—as well as `enablePrometheus` and `webServer.pprofEnable`—are deprecated as of v0.72.0. They will remain available until v0.80.0 is released, and may be removed in v0.80.0 or later.

If you still rely on the legacy frps metrics endpoint, enabling `webServer` and setting `enablePrometheus = true` in `frps.toml` exposes Prometheus metrics at `http://{dashboard_addr}/metrics`. Migrate health probes, Prometheus scrapes, and profiling to `metricsServer`; the Dashboard and Admin APIs continue to use `webServer`.