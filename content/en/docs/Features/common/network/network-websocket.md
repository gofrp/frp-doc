---
title: "WebSocket and WSS Transport"
weight: 3
---

frp supports encapsulating communication between `frpc` and `frps` over WebSocket (`websocket`) or WebSocket Secure (`wss`), which is useful when network intermediaries or firewalls only allow HTTP/HTTPS traffic, or when placing `frps` behind a reverse proxy or CDN on port `443`.

## Difference Between `websocket` and `wss`

Both protocols encapsulate the frp tunnel in WebSocket binary frames using the HTTP upgrade path `/~!frp`, but they handle TLS at different layers:

| Protocol | Outer Connection | Direct to `frps` `bindPort` | Typical Use Case |
| :--- | :--- | :--- | :--- |
| `websocket` | Plain HTTP WebSocket upgrade (`ws://`) | Supported | Connecting directly to `frps` `bindPort` (or via a plain HTTP proxy). When `transport.tls.enable = true` (default), frp encrypts traffic with its own inner TLS layer inside the WebSocket tunnel. |
| `wss` | Standard TLS first, then HTTP WebSocket upgrade (`wss://`) | **Not supported** | Connecting through a TLS-terminating reverse proxy (such as Nginx or Caddy) or CDN. `frps` does not terminate outer TLS for `wss` on `bindPort`. |

In `frpc`, setting `transport.protocol = "wss"` automatically forces outer TLS on (regardless of `transport.tls.enable`), performs a standard TLS handshake with the remote endpoint first, and then sends the `GET /~!frp` WebSocket upgrade inside that TLS connection without adding a second inner frp TLS handshake.

On the server side, `frps` only recognizes plain `GET /~!frp` HTTP WebSocket upgrade requests on `bindPort` and **does not** terminate the outer TLS layer for `wss`. To use `wss`, you must place a TLS-terminating reverse proxy in front of `frps`, forward the plain WebSocket upgrade to `bindPort`, and point `frpc` to the reverse proxy.

## Plain `websocket` Configuration (Direct Connection)

When connecting directly to `frps` without an external TLS reverse proxy, use `transport.protocol = "websocket"`:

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

Because `transport.tls.enable` defaults to `true` (since v0.50.0), `frpc` and `frps` still encrypt the tunnel traffic inside the WebSocket connection using frp's built-in TLS.

## `wss` Configuration (With a TLS-Terminating Reverse Proxy)

When using `wss`, the connection flow is:

`frpc (wss: TLS + WebSocket)` -> `Reverse Proxy (terminates TLS on e.g. 443)` -> `frps (plain WebSocket on bindPort, e.g. 127.0.0.1:7000)`

### 1. Server Configuration (`frps.toml`)

Keep `frps` listening for plain connections on `bindPort`. If `frps` only accepts connections forwarded by a reverse proxy on the same host, you can bind `bindAddr` to `127.0.0.1`:

```toml
# frps.toml
bindAddr = "127.0.0.1"
bindPort = 7000

auth.method = "token"
auth.token = "your-token"
```

**Important: Do not enable `transport.tls.force = true` on `frps`** (and do not set `transport.tls.trustedCaFile` in `frps.toml`, which enables `transport.tls.force = true` by default). In `wss` mode, outer TLS is terminated by the reverse proxy, and `frpc` does not perform a second inner TLS handshake inside the WebSocket stream. If `transport.tls.force = true` is set, `frps` will reject the forwarded WebSocket stream as a non-TLS connection.

Because the reverse-proxy-to-`frps` hop carries plain WebSocket traffic without an inner frp TLS layer, keep `frps` on loopback (`127.0.0.1`) when co-located with the reverse proxy; if the reverse proxy and `frps` run on different hosts, keep that backend link on a private network or protect it separately.

### 2. Reverse Proxy Configuration

`frpc` initiates the WebSocket handshake at the fixed path `/~!frp`. Configure your reverse proxy to terminate TLS and forward `/~!frp` to `frps`'s `bindPort` as an HTTP/1.1 WebSocket upgrade without rewriting or stripping the `/~!frp` path.

#### Nginx Example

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

Key notes for Nginx:
- Use `proxy_http_version 1.1;` together with `Upgrade` and `Connection` headers so Nginx forwards the WebSocket upgrade properly.
- Do **not** append a trailing slash to `proxy_pass` (for example, `http://127.0.0.1:7000/`), as that would strip `/~!frp` and prevent `frps` from matching the WebSocket listener.
- Increase `proxy_read_timeout` and `proxy_send_timeout` so long-lived tunnel connections are not closed prematurely when idle.

#### Caddy Example

```caddyfile
frp.example.com {
    handle /~!frp {
        reverse_proxy 127.0.0.1:7000
    }
}
```

Caddy automatically terminates TLS and, in `reverse_proxy`, uses HTTP/1.1 with automatic `Upgrade` and `Connection` header forwarding for WebSocket connections while preserving the `/~!frp` path.

### 3. Client Configuration (`frpc.toml`)

Point `serverAddr` and `serverPort` in `frpc.toml` to the reverse proxy's address and HTTPS port, and set `transport.protocol = "wss"`:

```toml
# frpc.toml
serverAddr = "frp.example.com"
serverPort = 443
transport.protocol = "wss"

auth.method = "token"
auth.token = "your-token"

# Verify the reverse proxy's TLS certificate using system CAs (v0.72.0+)
transport.tls.useSystemCa = true

[[proxies]]
name = "ssh"
type = "tcp"
localIP = "127.0.0.1"
localPort = 22
remotePort = 6000
```

#### TLS Certificate Verification and `serverName`

- **`transport.tls.useSystemCa` and `transport.tls.trustedCaFile`**: By default, `frpc` skips server certificate verification unless a trust source is configured. In v0.72.0+, set `transport.tls.useSystemCa = true` to verify certificates signed by public CAs (such as Let's Encrypt) against the operating system's root CA store. For a private CA—or on frp versions earlier than v0.72.0—set `transport.tls.trustedCaFile` to the CA certificate file (for example, your custom `ca.crt`, or your OS CA bundle path). In v0.72.0+, both options can also be combined to trust system CAs plus additional private CAs.
- **`transport.tls.serverName`**: Specifies both the TLS SNI / certificate verification hostname and the HTTP `Host` header sent in the `wss` upgrade request (`wss://<serverName>/~!frp`). It defaults to `serverAddr`. If `serverAddr` is an IP address (or differs from the domain configured on the reverse proxy and certificate), set `transport.tls.serverName` explicitly:

```toml
# frpc.toml
serverAddr = "203.0.113.10"
serverPort = 443
transport.protocol = "wss"
transport.tls.serverName = "frp.example.com"
transport.tls.useSystemCa = true
```

## Troubleshooting Common Errors

### `connect to server error: unexpected EOF`

This error typically occurs when `transport.protocol = "wss"` is set in `frpc.toml` while `serverAddr` and `serverPort` point **directly** to `frps`'s `bindPort`:

- `frpc` starts with an outer TLS ClientHello (`0x16`), so `frps`'s multiplexer on `bindPort` does not match the plain `GET /~!frp` WebSocket prefix and routes the connection to frp's TLS listener (or the HTTPS vhost muxer if `vhostHTTPSPort` shares `bindPort`) instead.
- On frp's TLS listener, `frps` completes the TLS handshake and expects binary yamux/frp frames, receives the HTTP `GET /~!frp` upgrade request, and closes the connection immediately, resulting in `unexpected EOF` on `frpc`.

**Fix**: Either use `transport.protocol = "websocket"` when connecting directly to `frps` `bindPort`, or place a TLS-terminating reverse proxy in front of `frps` and point `frpc` to the reverse proxy's HTTPS port.

### `non-TLS connection received on a TlsOnly server` on `frps`

This occurs on `frps` when `transport.tls.force = true` (or `transport.tls.trustedCaFile`) is configured in `frps.toml` behind a TLS-terminating reverse proxy. Remove `transport.tls.force = true` from `frps.toml` (or enforce client certificate verification on the reverse proxy instead).

### Reverse Proxy Returns `400`, `404`, or `502`

- Ensure HTTP/1.1 WebSocket upgrade headers (`proxy_http_version 1.1`, `Upgrade`, and `Connection`) are configured on the reverse proxy.
- Verify that the `/~!frp` path is forwarded unchanged to `frps` `bindPort` (no path stripping in `proxy_pass`).
- When connecting via IP address to a domain-based virtual host, set `transport.tls.serverName` in `frpc.toml` to match the reverse proxy's domain name.
