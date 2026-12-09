---
title: "通用配置"
weight: 1
description: >
  通用配置结构。
---

### LogConfig

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| to | string | 日志输出文件路径，如果为 console，则会将日志打印在标准输出中。 | No |
| level | string | 日志级别，可选值为 trace, debug, info, warn, error，默认级别为 info。 | No |
| maxDays | int | 日志文件最多保留天数，默认为 3 天。 | No |
| disablePrintColor | bool | 禁用标准输出中的日志颜色。 | No |

### WebServerConfig

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| addr | string | webServer 监听地址，默认为 127.0.0.1。 | No |
| port | int | webServer 监听端口。| Yes |
| user | string | HTTP BasicAuth 用户名。| No |
| password | string | HTTP BasicAuth 密码。 | No |
| assetsDir | string | 静态资源目录，Dashboard 使用的资源默认打包在二进制文件中，通过指定此参数使用自定义的静态资源。 | No |
| pprofEnable | bool | 启动 Go HTTP pprof，用于应用调试。自 v0.72.0 起已废弃（可能在 v0.80.0 及之后移除），请改用 `metricsServer.pprofEnable`。 | No |
| tls | [TLSConfig](#tlsconfig) | Dashboard 启用 HTTPS 的 TLS 相关配置。 | No |

### MetricsServerConfig

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| addr | string | metricsServer 监听地址，默认为 127.0.0.1。 | No |
| port | int | metricsServer 监听端口，设为 0 表示关闭（默认）。 | No |
| user | string | HTTP BasicAuth 用户名，用于保护 `/metrics` 与 pprof 端点；`/healthz` 保持匿名访问。 | No |
| password | string | HTTP BasicAuth 密码。 | No |
| pprofEnable | bool | 显式启用该端口上的 Go HTTP pprof（不包含 `/debug/pprof/cmdline`）。 | No |
| tls | [TLSConfig](#tlsconfig) | metricsServer 可选 TLS 配置，独立于 `webServer`。 | No |

### TLSConfig

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| certFile | string | TLS 证书文件路径。 | Yes |
| keyFile | string | TLS 密钥文件路径。 | Yes |
| trustedCaFile | string | CA 证书文件路径。 | No |
| useSystemCa | bool | 使用系统根证书校验服务端证书（v0.72.0 新增）。若同时配置 `trustedCaFile`，会叠加到系统 CA 池中。仅支持用于 frpc 的 `transport.tls`。 | No |
| serverName | string | TLS Server 名称。 | No |

### QUICOptions

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| keepalivePeriod | int | 默认值为 10 秒。 | No |
| maxIdleTimeout | int | 默认值为 30 秒。 | No |
| maxIncomingStreams | int | 默认值为 100000。 | No |

### PortsRange

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| start | int | 起始端口。 | No |
| end | int | 终止端口。 | No |
| single | int | 单一端口。 | No |

### HeaderOperations

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| set | map[string]string | 在 Header 中设置指定的 KV 值。 | No |

### HTTPHeader

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| name | string | Header 名称。 | Yes |
| value | string | Header 值。 | Yes |

### ValueSource

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| type | string | 数据源类型，可选值为 "file" 和 "exec"。 | Yes |
| file | [FileSource](#filesource) | 文件数据源配置，当 type 为 "file" 时必填。 | No |
| exec | [ExecSource](#execsource) | 外部命令数据源配置，当 type 为 "exec" 时必填。需要启动时添加 `--allow-unsafe=TokenSourceExec` 参数。 | No |

### FileSource

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| path | string | 文件路径。 | Yes |

### ExecSource

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| command | string | 要执行的命令路径。 | Yes |
| args | []string | 命令参数列表。 | No |
| env | [][ExecEnvVar](#execenvvar) | 额外的环境变量。 | No |

### ExecEnvVar

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| name | string | 环境变量名称。 | Yes |
| value | string | 环境变量值。 | Yes |

### NatTraversalConfig

| Field | Type | Description | Required |
| :--- | :--- | :--- | :--- |
| disableAssistedAddrs | bool | 禁用本地网络接口地址的辅助连接。当启用时，仅使用通过 STUN 发现的公网地址进行 NAT 打洞，避免使用可能较慢的本地网络接口（如 VPN）。默认为 false。 | No |
