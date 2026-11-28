# Premium API

Subscription management system with encryption based on domain hashes. Lets providers customize the app appearance, server parameters, and notifications for their users.

## Overview

When a subscription is added, the app extracts the domain from the URL and requests the provider configuration through the encrypted API. The domain is never transmitted in plaintext — a SHA-256 hash is used.

---

## API

### Endpoint

```
GET /api/subscription/config?h=<sha256hex>&hwid=<sha256hex>
```

### Request

| Parameter | Type | Required | Description |
| --- | --- | --- | --- |
| `h` | string | yes | SHA-256 hash of the domain (64 hex characters) |
| `hwid` | string | no | SHA-256 hash of the device HWID (64 hex characters). Used to check the device limit |

The hash is computed from the lowercased domain:

```
SHA256("example.com") → "a379a6f6eeafb9a55e378c118034e2751e682fab9f2d30ab13d2125586ce1947"
```

### Response

An HTTP `200` response contains the encrypted configuration:

```json
{
    "encrypted": true,
    "iv": "<base64>",
    "data": "<base64>",
    "tag": "<base64>"
}
```

The server returns an `ETag`. Pass it in `If-None-Match` to get an empty `304` when the configuration is unchanged. HTTP responses carry `Cache-Control: no-store`. Errors such as `400` for invalid `h` and `404` for an unknown or unverified domain are plain JSON.

### Response fields (after decryption)

| Field | Type | Description |
| --- | --- | --- |
| `success` | boolean | Whether the request succeeded |
| `domain` | string | Subscription domain |
| `isPremium` | boolean | Whether the provider has Premium active |
| `deviceLimitExceeded` | boolean? | The device was denied Premium under the limit (see [Device limits](#device-limits)) |
| `logoUrl` | string? | URL of the provider logo |
| `settings` | object | Provider settings (see below) |
| `theme` | object | Custom theme (see below) |

### Rate Limit

Back off before retrying after a `429` response.

---

## Encryption

API responses are encrypted with the AES-256-GCM algorithm. The encryption key is derived from the domain — only a client that knows the original domain and combination can decrypt the response.

Response components:

| Field | Description |
|---|---|
| `iv` | Initialization vector (base64, 12 bytes) |
| `data` | Encrypted data (base64) |
| `tag` | Authentication tag (base64, 16 bytes) |

> Key derivation details and the encryption implementation are internal and are not published.

---

## Configuration structure

### Provider settings (`settings`)

#### Basic

| Field | Type | Description |
|---|---|---|
| `serverDescription` | string | Server description (up to 30 characters) |
| `alwaysHwidEnable` | boolean | Force sending the HWID (the user cannot disable it) |
| `expiryNotifications` | boolean | Local notifications about subscription expiry |
| `showServerDescription` | boolean | Show server descriptions. Defaults to `true` |
| `keepExpanded` | boolean / null | Keep this subscription expanded by default; the user can override it (see below) |

#### Keep subscription expanded {#keep-expanded}

Set this option in the provider's Premium panel. It is delivered through the existing configuration API as `settings.keepExpanded`, not as a subscription HTTP header:

```json
{
  "settings": {
    "keepExpanded": true
  }
}
```

`true` keeps the provider's list expanded on Home and Servers. `false`, `null` or an absent field allows collapsing by default. The provider default requires active Premium. This is a default, not a lock: the user can enable or disable **Keep expanded** in the subscription's three-dot settings menu. Their explicit choice survives restarts and subscription updates and overrides later provider changes.

While enabled, individual collapse and “Collapse all” leave this subscription expanded. Other subscriptions and manually added servers are unaffected. Supported on iOS/tvOS, Android/TV and Desktop; older clients ignore the optional field.

#### Domain fronting and fragmentation

| Field | Type | Description |
|---|---|---|
| `resolveAddress` | string | IP for domain fronting |
| `hostHeader` | string | Host header for domain fronting |
| `fragmentEnabled` | boolean | TCP fragmentation in hev-socks5-tunnel |
| `fragmentLength` | string | Fragment length range (e.g. `"10-30"`) |
| `fragmentInterval` | string | Interval range (e.g. `"20-40"` ms) |
| `fragmentPackets` | string | Number of fragments (e.g. `"5-10"`) |

#### DNS resolution of the server address (DoH)

| Field | Type | Description |
|---|---|---|
| `serverAddressResolveEnable` | boolean | Pre-resolve the server address via DoH |
| `serverAddressResolveDnsDomain` | string | DoH server URL (e.g. `https://common.dot.dns.yandex.net/dns-query`) |
| `serverAddressResolveDnsIp` | string | DoH server IP (used before its domain is resolved) |

#### Lite Mode

A simplified interface with links to the bot, channel, support, and (optionally) premium. More about icons — [icon-presets.md](icon-presets.md).

| Field | Type | Description |
|---|---|---|
| `liteMode` | boolean | Enable the simplified mode |
| `botUrl` | string? | Link to the Telegram bot |
| `channelUrl` | string? | Link to the Telegram channel |
| `supportUrl` | string? | Link to support |
| `botIconKey` | string? | Bot icon key from the preset set (see [icon-presets.md](icon-presets.md)) |
| `channelIconKey` | string? | Channel icon key |
| `supportIconKey` | string? | Support icon key |

> `null` or an unknown key → the client uses the default icon (`send` for the bot, `megaphone` for the channel, `help` for support).

#### Admin access (admin HWIDs)

Devices in the `adminHwids` list can:

- View and edit server configs directly in the app.
- Send provider notifications **without moderation** (auto-approve when matching `targetSegment.hwid`).

Details — [admin-hwids.md](admin-hwids.md).

| Field        | Type       | Description                             |
|--------------|------------|-----------------------------------------|
| `adminHwids` | `string[]` | List of HWIDs of devices with admin rights |

#### Subscription banner

An arbitrary-color banner inside the subscription card. Used for announcements and maintenance notices ("maintenance on server N"). Shown to **all** subscribers.

| Field | Type | Description |
|---|---|---|
| `bannerEnabled` | boolean | Show the banner |
| `bannerText` | string? | Banner text |
| `bannerTextColor` | string? | Banner text color in `#RRGGBB` format |
| `bannerButtonTextColor` | string? | Button label color in `#RRGGBB` format |
| `bannerButtonText` | string? | Button text (if empty — the button is hidden) |
| `bannerButtonUrl` | string? | Button URL |
| `bannerBgColor` | string? | Banner background color (hex, e.g. `"#E53E3E"`, defaults to red) |
| `bannerButtonColor` | string? | Button color (hex, defaults to green) |

#### Expiry banner

A separate banner for subscriptions expiring in **3 days or less**, or already expired (the client uses the subscription expiry date). Prompts the user to renew. Its field set is independent from the banner above.

| Field | Type | Description |
|---|---|---|
| `expiryBannerEnabled` | boolean | Show the expiry banner |
| `expiryBannerText` | string? | Banner text |
| `expiryBannerButtonText` | string? | Button text (if empty — the button is hidden) |
| `expiryBannerButtonUrl` | string? | Button URL (if unset — the button is not shown) |
| `expiryBannerBgColor` | string? | Background color (hex, defaults to `"#D97706"`) |
| `expiryBannerButtonColor` | string? | Button color (hex, defaults to green) |
| `expiryBannerTextColor` | string? | Banner text color (hex) |
| `expiryBannerButtonTextColor` | string? | Button label color (hex) |

**Priority:** the regular announcement/maintenance banner takes precedence over the ordinary expiry banner. The latter is enabled by the panel or a non-empty `expiry-banner-text` header and is shown within 3 days of expiry or after expiry. A separate renewal reminder, when configured, retains its own display rules.

All seven content/color fields can be overridden via [expiry banner headers](app-management.md#expiry-banner-headers), including the post-expiry renewal reminder. The user subscription's expiry date still comes from `subscription-userinfo`.

Platforms: iOS, Android, Desktop (incy-linux).

In the settings of a verified domain, the provider can submit a separate **Renewal reminders** template for moderation. Once approved and enabled, the template is returned in `settings.retention`. It sets a 1–30 day trigger (`exact` for the selected number of days, `within` for that window), reminder text, a post-expiry banner and an HTTPS renewal link. The individual subscription's expiry date stays on the device.

#### Default values

| Field | Type | Description |
|---|---|---|
| `showOnHome` | boolean? | Show the subscription on the home screen |
| `tunnelDns` | string? | Tunnel DNS servers, for example `1.1.1.1,8.8.8.8` |
| `tunnelMtu` | number? | Tunnel MTU in the 1280–1500 range |

The client applies these defaults to each subscription until the user sets their own value for the corresponding field.

#### Forced settings

Override the user's choice in the app settings while the subscription is active.

| Field                  | Type      | Description                                                                                            |
|------------------------|-----------|-------------------------------------------------------------------------------------------------------|
| `forceConnectionStyle` | `string?` | Connection button style: `"classic"` (large round button) or `"compact"` (narrow toggle at the bottom) |

#### Ping and sorting

Applied on the first connection of a subscription. On iOS and Android these values are set **per-subscription** (each subscription has its own ping/protocol/sort/style); the user can override them in the subscription settings. On Desktop they override the app's global settings.

| Field | Type | Description |
|---|---|---|
| `defaultPingProtocol` | string? | Ping type: `incy`, `tcp`, `proxy_head`, `proxy_get`, `icmp` |
| `pingTestUrl` | string? | URL for HTTP ping (used with `incy` / `proxy_head` / `proxy_get`) |
| `defaultSortOrder` | string? | Server sorting: `none`, `ping`, `name` |
| `defaultPingDisplayFormat` | string? | Ping display style: `time` (numbers, ms), `bars` (bar gauge), `both` (numbers + gauge), or `dots` (green dots — responded/not). The `dots` mode is iOS-only; Android/Desktop show `time`/`bars`/`both` |
| `pingOnUpdate` | boolean? | Auto-ping all servers after a subscription update |

`incy` — **INCY Ping**: a real HTTP GET through the proxy, but the value is divided by ~3.3 so it reads like a familiar ping instead of the full proxied round-trip. The app's default method.

#### Content

| Field | Type | Description |
|---|---|---|
| `announceUrl` | string? | URL for the provider's in-app announcements |
| `webPageUrl` | string? | Link to the provider's web page |

#### Fallback domains (`fallbackHosts`)

| Field | Type | Description |
|---|---|---|
| `fallbackHosts` | string[] | List of fallback hosts. If the main subscription domain does not respond during an update, the client retries the same request, substituting these hosts one by one (only the host changes, the path/token stay the same). They are tried top to bottom. |

> The client caches `fallbackHosts` on the subscription, so the fallback works even when the main domain is completely unreachable. On `404`/`410` (subscription deleted) the fallback is not attempted. In the premium panel it is set via the "Fallback" button next to the domain.

### Custom theme (`theme`)

An extended palette, applied only when the user sees a premium subscription. Supports flat colors and 2-4-stop gradients.

#### Flat colors

| Field | Type | Description |
|---|---|---|
| `enabled` | boolean | Custom theme enabled |
| `darkMode` | boolean | Dark mode |
| `accent` | string | Primary accent color (hex, e.g. `"#FF6B6B"`) |
| `accentSecondary` | string | Secondary accent color |
| `background` | string | Background color |
| `card` | string | Card color |
| `surface` | string | Surface color |
| `textPrimary` | string | Primary text color |
| `textSecondary` | string | Secondary text color |

#### Gradients

If set, overrides the flat `accent`/`accentSecondary` for accent elements and `background` for the background.

| Field | Type | Description |
|---|---|---|
| `accentGradient.stops` | GradientStop[] | 2-4 stops (`{ color, position }`), `position` in the range `0.0..1.0` |
| `accentGradient.angle` | number | Gradient angle in degrees `0..360` |
| `backgroundGradient.enabled` | boolean | Enable a gradient background |
| `backgroundGradient.stops` | GradientStop[] | 2-3 stops |
| `backgroundGradient.angle` | number | Gradient angle |

Each stop:

```json
{ "color": "#B8D94A", "position": 0.0 }
```

---

## Device limits

Premium providers have plans with a limit on the number of devices. The limit is set by the provider's `maxDevices` field.

### How it works

1. The client sends `hwid=SHA256(rawHwid)` in the configuration request
2. When Premium is active and a limit is set, the server checks whether the device with this `hwidHash` is registered for the **requested domain**
3. A device already registered for that domain can use Premium
4. For a new device-and-domain pair, the server checks the provider's total device count:
   - If `totalDevices < maxDevices` — premium is granted
   - If `totalDevices >= maxDevices` — `isPremium: false` + `deviceLimitExceeded: true` is returned

### Client behavior on `deviceLimitExceeded: true`

- Premium features are disabled (as with `isPremium: false`)
- The provider's custom theme is not applied
- Premium settings (fragmentation, fronting, etc.) are not used
- The VPN keeps working in basic mode
- The device is registered (but without premium)

### Plans

A positive integer `maxDevices` sets the limit. `0` and `null` mean unlimited. Choose the limit in [Premium billing](premium-billing.md).

Panel operations such as notifications, domain migration and Refresh all devices have a separate threshold. At 120% of the device limit, the panel returns `403` with code `DEVICE_LIMIT_EXCEEDED`. Enterprise and unlimited accounts are exempt from this threshold.

---

## Device registration

When a subscription is added, the app registers the device to track active connections and push notifications.

### Registration data

| Field | Type | Description |
| --- | --- | --- |
| `hwid` | string | Device hardware identifier ([more](hwid.md)) |
| `hwidHash` | string | SHA-256 hash of the HWID (for server-side limit checks) |
| `uid` | string | Anonymous device UID |
| `platform` | string | `"android"`, `"ios"`, `"linux"`, `"windows"`, `"macos"` |
| `appVersion` | string | App version |
| `osVersion` | string | OS version |
| `locale` | string | Device language |
| `subscriptionDomainHash` | string | SHA-256 hash of the subscription domain |
| `fcmToken` | string | Push token for notifications (FCM / APNs) |
| `lastActive` | timestamp | Time of last activity |

> The `hwidHash` field is added during registration and is used by the server to check the device limit without knowing the original HWID.

### Subscription synchronization

For a subscription migration, the server writes the replacement domain to `subscriptionNewDomain` and sets `subscriptionNeedsSync = true` in the device record. The app reads the new domain and uses it to migrate the URL. The [Refresh all devices](#force-refresh) command uses the separate `subscriptionForceRefreshAt` field and refreshes subscriptions at their current URLs.

### Force subscription refresh {#force-refresh}

In the [web panel](https://web.incy-panel.com), open **Domains → Refresh all devices**. The command requires active Premium and covers all the provider's verified domains except deleted ones. The panel starts a background job through `POST /api/subscription/force-refresh` with the current account's `providerId`. The job sets `subscriptionForceRefreshAt` to the command time and `subscriptionNeedsSync = true` on the device records. The panel counts devices for which the command was recorded.

On Android/Android TV, Apple and Desktop, the client reads the marker and refreshes each enabled subscription for that domain even if its regular interval has yet to elapse. The client saves received commands locally and marks each one complete after the update is fetched and stored. It retries after errors or interruption when it can run again. Background execution depends on the platform and network availability.

---

## Caching

- **In-memory cache:** the configuration is kept in memory for the duration of the app session
- **Disk cache:** stored in SecureStorage for offline access
- **Fallback:** on a `503` error the cached configuration is used
- **Cleanup:** the configuration is removed from the cache if the domain is no longer premium

---

## Certificate Pinning

Requests to the Premium API on Android and Desktop are protected by certificate pinning (SHA-256 pins of the TLS certificate). This prevents MITM attacks on the communication channel with the API.

## Approval of subscription-header migrations

`GET /api/subscription/resolve?h=<sourceHash>&target=<targetHash>&origin=<responseHostHash>` checks verification and ownership of the source, target and actual response domains. All values are SHA-256 hashes of lowercase hostnames. The response contains `success`, `approved`, `sourceHash`, `targetHash`, `originHash`, with `Cache-Control: no-store`. Approval creates no global domain mapping and needs no subscription URL/token. Clients validate all three echoed hashes and apply approval only to the current subscription. Missing `approved: true` means no approval. Invalid hashes return HTTP 400; verification failures return HTTP 503. Requests without `target` and `origin` retain the existing provider-wide domain resolution behavior.

Providers supply the new URL in the subscription HTTP response, not shared Premium settings: [new-domain / new-url](app-management.md#subscription-url-migration).
