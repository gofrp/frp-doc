---
title: "Web Interface"
weight: 40
---

Currently, frpc and frps have built-in corresponding web interfaces for user convenience.

## Server Dashboard

The server Dashboard provides a web interface (with dark mode support) to inspect frps status, connected and offline clients, proxy lists, and traffic statistics. Since v0.70.0, client and proxy views use server-side pagination, search, and proxy type filtering.

You need to specify the port used by the dashboard service in frps.toml to enable this feature:

```toml
# Default is 127.0.0.1, if you need public network access, change to 0.0.0.0.
webServer.addr = "0.0.0.0"
webServer.port = 7500
# dashboard username and password, optional, default is empty
webServer.user = "admin"
webServer.password = "admin"
```

Open your browser and access the Dashboard interface through `http://[server addr]:7500`, enter username and password `admin`.

You can also enable HTTPS interface by configuring TLS certificates:

```toml
webServer.tls.certFile = "server.crt"
webServer.tls.keyFile = "server.key"
```

### Client Management and `clientID`

*Added in v0.67.0*

The server Dashboard includes a Clients view showing online/offline status, connection history, metadata, and each online client's negotiated wire protocol (`v1` or `v2`, added in v0.69.0).

To distinguish multiple `frpc` deployments cleanly, you can set a unique `clientID` in `frpc.toml`:

```toml
# frpc.toml
clientID = "edge-node-01"
```

## Client Management Interface

The built-in Admin UI in frpc can help users query and manage client proxy status and configuration through a browser.

You need to specify the port used by the admin service in frpc.toml to enable this feature:

```toml
# frpc.toml
webServer.addr = "127.0.0.1"
webServer.port = 7400
webServer.user = "admin"
webServer.password = "admin"
```

Open your browser and access the Admin UI through `http://127.0.0.1:7400`.

### Dynamic Proxy Management (Store)

You can dynamically create, update, and delete proxies and visitors at runtime through the Web UI or API, without restarting frpc.

To enable this feature, configure `store.path` to specify a file for persisting the configurations:

```toml
# frpc.toml
[store]
path = "./db.json"
```

Note: The Client Management Interface (webServer) must be enabled to manage Store entries through the Web UI and API. Without webServer, Store data will still be loaded on startup, but cannot be modified at runtime.

Proxies and visitors managed through the Store are saved to disk and automatically restored on frpc restart. They work alongside proxies defined in the configuration file — Store entries take precedence when names conflict.

If you want to access the Admin UI from an external network environment, you can map port 7400 through frp, but you need to pay attention to security risks.

```toml
# frpc.toml
[[proxies]]
name = "admin_ui"
type = "tcp"
localPort = 7400
remotePort = 7400
```