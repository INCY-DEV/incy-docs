# Full Xray Configurations

A subscription can return full Xray-format JSON configurations with balancers, observatories, and custom routing. INCY adapts the client entry points and runtime settings before passing the configuration to Ferrum.

> **Wi-Fi / mobile-only servers (Premium):** add `only Wi-Fi` or `only Mobile` to the server name. See [network visibility rules and examples](subscription-format.md#network-visibility).

## Detection

A configuration is considered "full" if the JSON contains **both** fields:

- `inbounds` — incoming connections
- `outbounds` — outgoing connections

Any JSON object containing both `inbounds` and `outbounds` is recognized as a full configuration — regardless of whether it has balancers, observatories, or metadata.

## Format

### Single Configuration

```json
{
    "log": { "loglevel": "warning" },
    "dns": { "servers": [...] },
    "inbounds": [
        { "tag": "socks-in", "protocol": "socks", "port": 10808, "listen": "127.0.0.1" },
        { "tag": "http-in", "protocol": "http", "port": 10809, "listen": "127.0.0.1" }
    ],
    "outbounds": [
        { "tag": "proxy-1", "protocol": "vless", "settings": {...} },
        { "tag": "proxy-2", "protocol": "vless", "settings": {...} },
        { "tag": "direct", "protocol": "freedom" },
        { "tag": "block", "protocol": "blackhole" }
    ],
    "routing": {
        "domainStrategy": "IPIfNonMatch",
        "rules": [...],
        "balancers": [
            {
                "tag": "balancer-1",
                "selector": ["proxy-1", "proxy-2"],
                "strategy": { "type": "leastPing" }
            }
        ]
    },
    "burstObservatory": {
        "subjectSelector": ["proxy-1", "proxy-2"],
        "pingConfig": {
            "destination": "http://www.google.com/generate_204",
            "connectivity": "http://www.google.com/generate_204",
            "interval": "30s",
            "sampling": 2,
            "timeout": "5s"
        }
    },
    "stats": {}
}
```

### Array of Configurations

```json
[
    { "inbounds": [], "outbounds": [...], "routing": { "balancers": [...] }, "burstObservatory": {...} },
    { "inbounds": [], "outbounds": [...], "routing": { "balancers": [...] }, "burstObservatory": {...} }
]
```

Each array element with both fields imports as one server. Objects containing only `outbounds` are parsed as a list of individual servers. Balancer settings belong in a full configuration.

## Automatic Patching

On startup, the app automatically patches the configuration (`patchFullConfigInbounds`):

### 1. Logging

The app configures `log.loglevel` and its own error log. When writing to the app log, it sets `log.access: "none"`. Apple builds store the error log as `incy.log` in the app's log directory.

### 2. Inbounds

INCY adapts inbound listeners to the connection mode and local proxy settings. For portability, use `127.0.0.1:10808` for SOCKS/mixed and `127.0.0.1:10809` for a separate HTTP listener in your configuration.

Local SOCKS and HTTP proxy authentication is enabled by default on iOS and iPadOS. The app configures its own entry points according to the chosen settings and preserves authentication for internal hops in provider configurations.

### 3. Stats

If the configuration contains `burstObservatory` or `observatory` but does not contain `stats`, an empty `"stats": {}` object is added automatically.

### 4. DNS Direct Routing (preventing a circular dependency)

The observatory needs DNS before it has probe results. If the configuration declares its own DNS servers, configure their route in the JSON. For DNS that should go directly, point the matching rule to an existing `freedom` outbound. Provider rules keep their priority. The balancer author sets `fallbackTag`.

## Display in the UI

- Full configurations are displayed as a single server in the list
- Security and transport badges are hidden (the information is inside the config)
- If `meta` contains `serverDescription`, it is displayed as the server description
- The top-level `remarks` field sets the server name. If omitted, the name comes from the first supported proxy outbound.

## Specifics of Working with Full Configurations

### MPH Cache

The `mph_cache.dat` file was used by the former Xray cache mechanism. Current Ferrum clients process the configuration in the core.

### Geo Files (Geo Trimming)

Current clients use complete geo files. If you supply custom data sets, check that they contain all `geoip:` and `geosite:` tags referenced by the full configuration.

### DNS

A non-empty `dns.servers` list defines the provider’s DNS. The DNS server tags and routing settings are preserved.

When there is no server list, INCY can generate DNS from the selected routing profile. In that mode the client can narrow a supplied FakeDNS pool if it overlaps the tunnel DNS interface address. See [VPN DNS and FakeDNS](routing.md#vpn-dns--internal-versus-fakedns).

## Storage

The full JSON configuration is stored in the `fullConfigJson` field of the `VLESSConfig` model. At startup the app passes the adapted JSON to the core in full.
