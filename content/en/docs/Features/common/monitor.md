---
title: "Monitoring"
weight: 20
---

frp provides in-memory monitoring for the frps Dashboard and a dedicated `metricsServer` listener for health checks, Prometheus metrics, and optional profiling.

## Memory Monitoring

Monitoring data stored in memory is primarily used for Dashboard display. When the Dashboard feature (`webServer`) is enabled in frps configuration, memory monitoring is enabled by default.

Please note that monitoring data in memory will be cleared after each process restart, or retained for 7 days.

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
  - On `frps`, setting `metricsServer.port` automatically enables both Go runtime and frps business Prometheus metrics on `/metrics`, even when `webServer` is disabled and `enablePrometheus` is unset.
  - On `frpc`, setting `metricsServer.port` serves Go runtime metrics on `/metrics`, with no proxy, traffic, or client data.
- **`/debug/pprof/`**: Disabled by default. Set `metricsServer.pprofEnable = true` to expose profiling endpoints on this listener (`/debug/pprof/cmdline` is excluded).
- **Authentication and TLS**: Credentials and TLS on `metricsServer` are independent of `webServer`. When `user` and `password` are configured, both `/metrics` and profiling endpoints require HTTP Basic Auth, while `/healthz` remains anonymous.

## Legacy `webServer` Endpoints (Deprecated)

The `/healthz`, `/metrics`, and pprof endpoints on `webServer`—as well as `enablePrometheus` and `webServer.pprofEnable`—are deprecated as of v0.72.0. They will remain available until v0.80.0 is released, and may be removed in v0.80.0 or later.

If you still rely on the legacy frps metrics endpoint, enabling `webServer` and setting `enablePrometheus = true` in `frps.toml` exposes Prometheus metrics at `http://{dashboard_addr}/metrics`. Migrate health probes, Prometheus scrapes, and profiling to `metricsServer`; the Dashboard and Admin APIs continue to use `webServer`.