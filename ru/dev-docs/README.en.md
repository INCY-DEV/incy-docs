# Developer Documentation

Technical documentation for integrating with the INCY app.

## Contents

### Subscriptions and servers

- [Subscription format](subscription-format.md) — supported formats, protocols, HTTP headers
- [Share-link parameters](share-links.md) — VLESS, VMess, Trojan, Shadowsocks, Hysteria2, SOCKS5, WireGuard
- [Full Xray configurations](full-xray-config.md) — configs with balancers and observatories
- [App management](app-management.md) — HTTP headers and subscription parameters (`hide-url`, provider banner via `banner-*` headers, etc.)

### Routing

- [Routing](routing.md) — profiles, rules, DNS and geo-file updates
- [Autorouting](autorouting.md) — profiles with auto-update by URL

### Integration

- [Deep Links](deep-links.md) — control the app through links, including encrypted `incy://crypt1/<payload>`
- [Sending a subscription to TV](tv-relay.md) — pair a TV and import a subscription
- [HWID](hwid.md) — hardware device identifier
- [Premium API](premium-api.md) — encrypted provider config API, device limits, fallback domains (`fallbackHosts`)
- [Push notification API](push-api.md) — send notifications from your own service with a key, for Enterprise
- [Docs for AI (MCP)](ai-mcp.md) — access the reference from developer tools

### Provider settings

- [Preset icons](icon-presets.md) — icons for links in Lite Mode (bot / channel / support)
- [Admin access by HWID](admin-hwids.md) — editing configs on the device + auto-approve of push notifications
- [Provider push notifications](provider-notifications.md) — targeting, moderation, cancellation

### Premium and billing

- [Premium billing](premium-billing.md) — web checkout and renewals, Payred, Telegram linking, Mini App and referrals
- [VPN Auction](auction.md) — web bidding and balance, ads and SHA-256 deadline verification

### Examples

- [Link and parameter examples](examples.md) — ready-made examples for integration
