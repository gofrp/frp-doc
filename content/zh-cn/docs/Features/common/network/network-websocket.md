---
title: "WebSocket 与 WSS 传输"
weight: 3
---

frp 支持将 `frpc` 与 `frps` 之间的底层通信封装在 WebSocket（`websocket`）或 WebSocket Secure（`wss`）协议中。这在中间网络或防火墙仅放行 HTTP/HTTPS 流量，或者需要将 `frps` 隐藏在反向代理、CDN 的 `443` 端口之后时非常实用。

## `websocket` 与 `wss` 的区别

两种协议都会通过固定的 HTTP 升级路径 `/~!frp` 将 frp 隧道流量封装在 WebSocket 二进制帧中，但两者的 TLS 处理层级不同：

| 协议 | 外层连接方式 | 直连 `frps` `bindPort` | 典型适用场景 |
| :--- | :--- | :--- | :--- |
| `websocket` | 明文 HTTP WebSocket 升级（`ws://`） | 支持 | 直接连接 `frps` 的 `bindPort`（或经由普通 HTTP 反代转发）。当 `transport.tls.enable = true`（默认开启）时，frp 会在 WebSocket 隧道内部建立自身的 TLS 加密层。 |
| `wss` | 先建立标准外层 TLS，再发起 WebSocket 升级（`wss://`） | **不支持** | 经由终止 TLS 的反向代理（如 Nginx、Caddy）或 CDN 接入。`frps` 不会在 `bindPort` 上解开 `wss` 的外层 TLS。 |

在 `frpc` 端，当配置 `transport.protocol = "wss"` 时，客户端会强制启用外层 TLS（无论 `transport.tls.enable` 如何设置），先与对端完成标准 TLS 握手，再在该 TLS 连接内部发送 `GET /~!frp` 的 WebSocket 升级请求，且不会在 WebSocket 流内部再叠加第二层 frp TLS 握手。

在服务端，`frps` 在 `bindPort` 上仅识别明文的 `GET /~!frp` HTTP WebSocket 升级请求，**不会**为 `wss` 解开外层 TLS。因此，如果要使用 `wss`，必须在 `frps` 前面部署一个负责 TLS 终止（TLS Termination）的反向代理，由反代解开 TLS 后将明文 WebSocket 升级请求转发到 `frps` 的 `bindPort`，并将 `frpc` 指向该反向代理。

## 明文 `websocket` 配置（直连模式）

如果不经过外部 TLS 反向代理、由 `frpc` 直接连接 `frps`，请使用 `transport.protocol = "websocket"`：

```toml
# frps.toml
bindPort = 7000
```

```toml
# frpc.toml
serverAddr = "x.x.x.x"
serverPort = 7000
transport.protocol = "websocket"
```

由于 `transport.tls.enable` 自 v0.50.0 起默认为 `true`，即使外层采用明文 WebSocket 握手，`frpc` 与 `frps` 仍会在 WebSocket 隧道内部通过 frp 内置的 TLS 对通信内容进行加密。

## `wss` 配置（配合 TLS 终止反向代理）

使用 `wss` 时，完整的通信链路为：

`frpc (wss: TLS + WebSocket)` -> `反向代理（在 443 等端口终止 TLS）` -> `frps（在 bindPort 接收明文 WebSocket，如 127.0.0.1:7000）`

### 1. 服务端配置（`frps.toml`）

保持 `frps` 在 `bindPort` 上接收明文连接。如果 `frps` 仅接收本机反向代理转发过来的连接，可以将 `bindAddr` 绑定为 `127.0.0.1`：

```toml
# frps.toml
bindAddr = "127.0.0.1"
bindPort = 7000

auth.method = "token"
auth.token = "your-token"
```

**重要提示：不要在 `frps.toml` 中开启 `transport.tls.force = true`**（也不要在 `frps.toml` 中配置 `transport.tls.trustedCaFile`，否则默认会自动开启 `transport.tls.force = true`）。在 `wss` 模式下，外层 TLS 已在反向代理处终止，而 `frpc` 不会在 WebSocket 流内部再次发起内层 TLS 握手；若开启 `transport.tls.force = true`，`frps` 会因检测到 WebSocket 内部为非 TLS 流量而拒绝连接。

由于反向代理到 `frps` 之间传输的是不带内层 frp TLS 的明文 WebSocket 流量，同机部署时建议将 `frps` 仅监听在回环地址（`127.0.0.1`）；若反向代理与 `frps` 部署在不同主机，请确保这段后端链路位于私有网络内或另行加密保护。

### 2. 反向代理配置

`frpc` 固定向 `/~!frp` 路径发起 WebSocket 升级请求。请在反向代理上完成 TLS 终止，并将 `/~!frp` 原样（不要重写或剥离路径）通过 HTTP/1.1 WebSocket 升级转发到 `frps` 的 `bindPort`。

#### Nginx 配置示例

```nginx
server {
    listen 443 ssl;
    server_name frp.example.com;

    ssl_certificate     /etc/nginx/certs/fullchain.pem;
    ssl_certificate_key /etc/nginx/certs/privkey.pem;

    location /~!frp {
        proxy_pass http://127.0.0.1:7000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection "upgrade";
        proxy_set_header Host $host;
        proxy_read_timeout 3600s;
        proxy_send_timeout 3600s;
    }
}
```

Nginx 配置要点：
- 必须同时配置 `proxy_http_version 1.1;` 以及 `Upgrade`、`Connection` 请求头，才能正确转发 WebSocket 升级握手。
- `proxy_pass` 末尾**不要**加斜杠 `/`（例如不要写成 `http://127.0.0.1:7000/`），否则 Nginx 会剥离 `/~!frp` 前缀，导致 `frps` 无法匹配 WebSocket 监听器。
- 建议适当调大 `proxy_read_timeout` 和 `proxy_send_timeout`，避免长连接隧道在空闲时被 Nginx 提前断开。

#### Caddy 配置示例

```caddyfile
frp.example.com {
    handle /~!frp {
        reverse_proxy 127.0.0.1:7000
    }
}
```

Caddy 会自动完成 TLS 终止，且其 `reverse_proxy` 默认使用 HTTP/1.1 向上游明文端口转发，自动透传 WebSocket 所需的 `Upgrade` 和 `Connection` 头，并保留 `/~!frp` 路径。

### 3. 客户端配置（`frpc.toml`）

在 `frpc.toml` 中将 `serverAddr` 和 `serverPort` 指向反向代理的地址和 HTTPS 端口，并设置 `transport.protocol = "wss"`：

```toml
# frpc.toml
serverAddr = "frp.example.com"
serverPort = 443
transport.protocol = "wss"

auth.method = "token"
auth.token = "your-token"

# 使用系统根证书校验反向代理的 TLS 证书（v0.72.0+）
transport.tls.useSystemCa = true

[[proxies]]
name = "ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 6000
```

#### TLS 证书校验与 `serverName` 说明

- **`transport.tls.useSystemCa` 与 `transport.tls.trustedCaFile`**：默认情况下，若未配置信任源，`frpc` 不会校验证书合法性。在 v0.72.0 及以上版本中，对于 Let's Encrypt 等公共 CA 签发的证书，推荐设置 `transport.tls.useSystemCa = true` 直接使用操作系统根证书库进行校验。若使用私有或自签 CA，或在低于 v0.72.0 的旧版本中，请将 `transport.tls.trustedCaFile` 指向对应的 CA 证书文件（例如自定义的 `ca.crt` 或系统根证书包路径）。在 v0.72.0 及以上版本中，两者也可同时配置以叠加信任。
- **`transport.tls.serverName`**：同时决定外层 TLS 握手的 SNI / 证书校验域名，以及 `wss` 升级请求中的 HTTP `Host` 头（`wss://<serverName>/~!frp`），默认与 `serverAddr` 一致。如果 `serverAddr` 填写的是 IP 地址（或与反向代理虚拟主机及证书域名不一致），必须显式设置 `transport.tls.serverName`：

```toml
# frpc.toml
serverAddr = "203.0.113.10"
serverPort = 443
transport.protocol = "wss"
transport.tls.serverName = "frp.example.com"
transport.tls.useSystemCa = true
```

## 常见错误排查

### `connect to server error: unexpected EOF`

当 `frpc.toml` 中设置了 `transport.protocol = "wss"`，但 `serverAddr` 和 `serverPort` **直接指向了 `frps` 的 `bindPort`** 时，通常会出现该报错：

- `frpc` 首先发送外层 TLS ClientHello（首字节 `0x16`），因此 `frps` 在 `bindPort` 上的多路复用器无法匹配明文的 `GET /~!frp` 前缀，会将该连接交给 frp 的 TLS 监听器（若 `vhostHTTPSPort` 与 `bindPort` 共用端口，则交给 HTTPS vhost 多路复用器）处理。
- 在 frp TLS 监听器上，`frps` 完成 TLS 握手后期望读取二进制的 yamux/frp 协议帧，却收到了 HTTP 的 `GET /~!frp` 升级请求，随即直接关闭连接，导致 `frpc` 报 `unexpected EOF`。

**解决方法**：如果直接连接 `frps` 的 `bindPort`，请改用 `transport.protocol = "websocket"`；如果必须使用 `wss`，请在 `frps` 前置 TLS 终止反向代理，并将 `frpc` 指向反向代理的 HTTPS 端口。

### `frps` 日志报 `non-TLS connection received on a TlsOnly server`

这是因为在反向代理后面的 `frps.toml` 中配置了 `transport.tls.force = true`（或配置了 `transport.tls.trustedCaFile`）。请移除 `frps.toml` 中的 `transport.tls.force = true`（如需双向证书认证，请改在反向代理层校验客户端证书）。

### 反向代理返回 `400`、`404` 或 `502`

- 检查反向代理是否正确开启了 HTTP/1.1 WebSocket 升级头（`proxy_http_version 1.1`、`Upgrade`、`Connection`）。
- 确认反向代理转发到 `frps` `bindPort` 时保留了 `/~!frp` 路径（例如检查 Nginx 的 `proxy_pass` 是否误加了末尾的 `/`）。
- 若 `frpc` 通过 IP 连接按域名分流的反向代理虚拟主机，请确认已在 `frpc.toml` 中配置 `transport.tls.serverName` 为对应域名。
