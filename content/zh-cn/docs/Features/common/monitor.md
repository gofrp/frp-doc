---
title: "监控"
weight: 20
---

frp 提供用于 frps Dashboard 展示的内存监控，以及用于健康检查、Prometheus 指标与可选性能分析（pprof）的独立监听端口 `metricsServer`。

## 内存监控

内存中存储的监控数据主要用于 Dashboard 展示。当在 frps 配置中开启 Dashboard（`webServer`）后，内存监控默认启用。

请注意，内存中的监控数据在每次重启进程后会被清空，最多保留 7 天。

自 v0.73.0 起，流式代理（`tcp`、`http`、`https`、`stcp`、`sudp`、`tcpmux`）会在活跃 I/O 期间增量上报流量指标（在发生读写时默认每 5 秒最多上报一次，并在关闭时执行最终刷新；若连接保持打开但变为空闲，未上报的字节会在下次读写或连接关闭时刷新），同时更新 Dashboard 内存监控与 Prometheus 指标，而不再等到连接断开才统计。基于数据包的 `udp` 代理会按批次刷新流量指标（每 1 秒或 64 KiB 刷新一次，并在工作连接关闭时执行最终刷新）。

## 独立监控端口 `metricsServer`（推荐）

*Added in v0.72.0*

`frps` 和 `frpc` 均支持通过独立的 `metricsServer` 监听端口提供健康检查、Prometheus 指标与可选 pprof 接口，无需开启或暴露 Dashboard 和管理 API。该端口默认关闭（`metricsServer.port = 0`），未指定地址时仅监听 `127.0.0.1`。

在 `frps.toml`（或 `frpc.toml`）中配置如下：

```toml
metricsServer.addr = "127.0.0.1"
metricsServer.port = 7501
metricsServer.user = "monitor"
metricsServer.password = "change-me"
# 可选 TLS，与 webServer 相互独立：
# metricsServer.tls.certFile = "metrics.crt"
# metricsServer.tls.keyFile = "metrics.key"
# pprof 默认关闭，需显式开启：
# metricsServer.pprofEnable = true
```

- **`/healthz`**：无需认证，返回空的 HTTP 200 响应。仅用于检测 HTTP 服务本身是否存活，不代表 `frpc` 已连上 `frps` 或代理已就绪。
- **`/metrics`**：
  - 在 `frps` 上，只要配置了 `metricsServer.port`，就会自动开启运行时与业务 Prometheus 指标，无需启用 `webServer` 或设置 `enablePrometheus`。自 v0.73.0 起，已离线且无活跃连接的代理的按代理维度时间序列（`frp_server_proxy_counts_detailed`、`frp_server_connection_counts`、`frp_server_traffic_in`、`frp_server_traffic_out`）会在离线满 30 分钟后被清理（每 1 分钟检查一次）。
  - 在 `frpc` 上，配置 `metricsServer.port` 后会在 `/metrics` 仅暴露 Go 运行时指标，不包含代理、流量或客户端业务数据。
- **`/debug/pprof/`**：默认关闭。设置 `metricsServer.pprofEnable = true` 后启用性能分析端点（不包含 `/debug/pprof/cmdline`）。
- **认证与 TLS**：`metricsServer` 的用户名密码与 TLS 配置独立于 `webServer`。配置了用户名密码时，`/metrics` 和 pprof 端点均需 HTTP Basic Auth 认证，`/healthz` 保持匿名访问。

## 旧版 `webServer` 监控端点（已废弃）

`webServer` 上的 `/healthz`、`/metrics` 与 pprof 端点，以及 `enablePrometheus` 和 `webServer.pprofEnable` 配置项已自 v0.72.0 起废弃。它们会继续保留至 v0.80.0 发布之前，并可能在 v0.80.0 及之后的版本中移除。

如仍需使用旧版接口，可在 `frps.toml` 中启用 `webServer` 并设置 `enablePrometheus = true`，通过 `http://{dashboard_addr}/metrics` 获取监控数据。建议将健康探针、Prometheus 采集与 pprof 迁移至 `metricsServer`，Dashboard 与管理 API 继续使用 `webServer`。
