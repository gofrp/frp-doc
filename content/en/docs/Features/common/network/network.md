---
title: "Communication Security and Optimization"
weight: 1
---

## Encryption and Compression

**Note: When TLS is enabled between frpc and frps, traffic will be globally encrypted, and encryption on individual proxies is no longer needed. This is enabled by default in newer versions.**

Each proxy can choose whether to enable encryption and compression features.

The encryption algorithm uses aes-128-cfb, and the compression algorithm uses snappy.

Specify in each proxy's configuration using the following parameters:

```toml
[[proxies]]
name = "ssh"
type = "tcp"
localPort = 22
remotePort = 6000
transport.useEncryption = true
transport.useCompression = true
```

By setting `transport.useEncryption = true`, the communication content between frpc and frps will be encrypted during transmission, effectively preventing transmission content from being intercepted.

If the transmitted packet length is long, setting `transport.useCompression = true` to compress the transmission content can effectively reduce network traffic between frpc and frps, speed up traffic forwarding, but will consume some additional CPU resources.

## TCP Multiplexing

The connection between client and server supports multiplexing, no longer requiring a connection to be created for each user request, reducing connection establishment latency and avoiding occupying large numbers of file descriptors, allowing frp to handle higher concurrency.

This feature is enabled by default. To disable it, configure in both frps.toml and frpc.toml. This configuration must be consistent between server and client:

```toml
# In both frps.toml and frpc.toml
transport.tcpMux = false
```

## Connection Pool

By default, frps will only request frpc to actively establish a connection with the backend service after a user request establishes a connection. When connection pooling is enabled for a specified proxy, frp will pre-establish a specified number of connections with the backend service. Each time a user request is received, a connection will be taken from the connection pool and associated with the user connection, avoiding the time of waiting to establish a connection with the backend service and passing control information between frpc and frps.

This feature is suitable for scenarios with a large number of short connections.

**Note: When TCP multiplexing is enabled, the improvement from connection pooling is limited and generally not needed in common scenarios.**

1. First, you can set the upper limit of connection pools that each proxy can create in frps.toml to avoid occupying large amounts of resources. Client settings exceeding this configuration will be adjusted to the current value:

    ```toml
    # frps.toml
    transport.maxPoolCount = 5
    ```

2. Enable connection pooling for the client in frpc.toml, specifying the number of pre-created connections:

    ```toml
    # frpc.toml
    transport.poolCount = 1
    ```

## KCP Protocol Support

The underlying communication protocol supports selecting KCP protocol. Compared to TCP, transmission efficiency is significantly improved in weak network environments, but there will be some additional traffic consumption.

Enable KCP protocol support:

1. Enable KCP protocol support in frps.toml, specifying a UDP port for receiving client requests:

    ```toml
    # frps.toml
    bindPort = 7000
    # kcp binds to UDP port, can be the same as bindPort
    kcpBindPort = 7000
    ```

2. Specify the protocol type to use in frpc.toml, other proxy configurations don't need to change:

    ```toml
    # frpc.toml
    serverAddr = "x.x.x.x"
    # serverPort specifies frps's kcpBindPort
    serverPort = 7000
    transport.protocol = "kcp"
    ```

## QUIC Protocol Support

The underlying communication protocol supports selecting QUIC protocol, which uses UDP transmission at the bottom layer, solving some problems with TCP, with higher transmission efficiency and lower connection latency.

Enable QUIC protocol support:

1. Enable QUIC protocol support in frps.toml, specifying a UDP port for receiving client requests:

    ```toml
    # frps.toml
    bindPort = 7000
    # QUIC binds to UDP port, can be the same as bindPort
    quicBindPort = 7000
    ```

2. Specify the protocol type to use in frpc.toml, other proxy configurations don't need to change:

    ```toml
    # frpc.toml
    serverAddr = "x.x.x.x"
    # serverPort specifies frps's quicBindPort
    serverPort = 7000
    transport.protocol = "quic"
    ```

## Wire Protocol (v1 / v2)

*Added in v0.69.0*

frp supports selecting the internal wire protocol used between `frpc` and `frps` via `transport.wireProtocol` in `frpc.toml`. Valid values are `"v1"` and `"v2"`, and the default remains `"v1"`.

```toml
# frpc.toml
serverAddr = "x.x.x.x"
serverPort = 7000
transport.wireProtocol = "v2"
```

- **Requirements**: Both `frpc` and `frps` must be upgraded to versions that support `v2` before enabling `transport.wireProtocol = "v2"`; a `v2`-enabled `frpc` cannot connect to an older `frps`. Online clients report their negotiated protocol (`v1` or `v2`) in the `frps` Dashboard and `/api/clients` API.
- **AEAD control-channel encryption**: When `v2` is enabled, the control channel negotiates AEAD encryption after the login handshake (`xchacha20-poly1305` and `aes-256-gcm`). `frpc` advertises its preferred order based on local AES-GCM hardware support, and `frps` selects the first supported algorithm.
- **UDP, SUDP, and XTCP**: Starting from v0.69.1, `v2` also applies to UDP/SUDP payloads and XTCP `NatHoleSid` messages (when enabling `v2` for SUDP, upgrade both the proxy and visitor `frpc` instances first, or keep them on `v1`). Starting from v0.71.0, `frpc` and `frps` negotiate a compact binary codec for UDP and SUDP payloads under `v2`, falling back to JSON when the peer does not support it (`v1` stays JSON).
- **Deprecation plan**: `v1` will be deprecated once `v2` becomes the default in a future release. It will remain supported until v0.78.0 is released, and may be removed in v0.78.0 or later.