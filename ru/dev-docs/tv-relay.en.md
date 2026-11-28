# Sending a subscription to TV

Move a subscription to Apple TV / Android TV from a phone — from any network,
even when the devices are in different parts of the city.

The key property: **the relay cannot read what passes through it**. The
subscription link is encrypted on the phone and decrypted only on the TV. The
server sees just two opaque blobs of bytes.

- **Endpoint:** `https://check.incytv.com`
- **Source code:** [INCY-DEV/incy-tv-relay](https://github.com/INCY-DEV/incy-tv-relay)
- **Image:** [ghcr.io/incy-dev/incy-tv-relay](https://github.com/orgs/INCY-DEV/packages/container/package/incy-tv-relay)

The code is fully open — you can verify the server really decrypts nothing, and
run your own relay if you prefer.

---

## How it works

An 8-character code appears on the TV. You type it on the phone (or scan the
QR) — and the subscription moves across.

```
TV                        Relay                     Phone
 │                          │                         │
 │  claims a code           │                         │
 │─────────────────────────>│                         │
 │                          │                         │
 │  shows                   │   reads parameters      │
 │  K7M2XQ4P + QR           │<────────────────────────│
 │                          │                         │
 │                          │   encrypts subscription │
 │                          │   with key from code    │
 │                          │                         │
 │                          │<─── ciphertext ─────────│
 │<─── ciphertext ──────────│                         │
 │                          │                         │
 │  decrypts                │  record is deleted      │
```

Both sides derive a shared encryption key **from the code alone**, using the
CPace protocol. The relay, observing the entire exchange, cannot derive that
key: it only sees public values from which the secret cannot be recovered.

!!! info "Why 8 characters is enough"
    Short codes usually mean weak protection. Not here: even with the traffic
    captured, an attacker **cannot brute-force the code on their own machine**.
    Each attempt to read the parameters requires a server request. The server
    allows five such requests per code and destroys the code on the sixth.

    That is why typing the code manually is as safe as scanning the QR — in
    both cases only the code travels, and the key is computed on the devices.

---

## What the server sees

| Data | Stored | Note |
|---|---|---|
| Subscription link | **no** | encrypted, server has no key |
| Provider name | **no** | inside the same ciphertext |
| Device IP addresses | Up to 60 seconds | used for request rate limiting |
| Transfer history | **no** | record deleted right after delivery |
| Two blobs of bytes | 5 minutes | then removed automatically |

Request bodies are not logged — they contain ciphertext, but logs tend to leak,
so they simply do not exist.

---

## Local transfer without the internet

On the same local network, the apps can transfer directly over TCP. They use the Bonjour service types `_incy-tv._tcp` and `_incyvpn._tcp` to discover TVs. The phone confirms a direct transfer when the TV acknowledges it. When both paths are available, the app reports one result from the local or relay transfer.

---

## API for integrations

Your bots and panels can push a subscription to a user's TV the same way. All
bodies are JSON; binary fields are base64url without padding.

### Claim a code

Called by the TV.

```http
POST /pair/init
Content-Type: application/json

{ "code": "K7M2XQ4P", "sid": "<16 bytes>", "ya": "<32 bytes>" }
```

| Response | Meaning |
|---|---|
| `204` | accepted |
| `409` | code taken — generate a new one and retry |
| `400` | malformed code or point |

### Read parameters

Called by the sender.

```http
GET /pair/K7M2XQ4P
```

```json
{ "sid": "<16 bytes>", "ya": "<32 bytes>" }
```

| Response | Meaning |
|---|---|
| `200` | parameters retrieved |
| `404` | code missing or expired |
| `429` | `too_many_attempts` means the code was destroyed; `rate_limited` means the IP request limit was hit |

!!! warning "Every call counts as an attempt"
    Each `GET /pair/{code}` request uses one attempt. Keep the returned parameters for the duration of the transfer.

### Send the subscription

```http
POST /pair/K7M2XQ4P/send
Content-Type: application/json

{ "yb": "<32 bytes>", "ct": "<nonce+ciphertext+tag>" }
```

| Response | Meaning |
|---|---|
| `204` | accepted |
| `404` | code missing or expired |
| `409` | subscription already sent (one-shot) |
| `413` | body larger than 64 KiB |

### Collect the subscription

Called by the TV. The request hangs up to 30 seconds waiting for the sender.

```http
GET /pair/K7M2XQ4P/result
```

| Response | Meaning |
|---|---|
| `200` | `{ "yb": …, "ct": … }`, record deleted immediately |
| `204` | nothing yet — repeat the request |
| `404` | code expired |

### Service endpoints

`GET /healthz` checks whether the service responds. `GET /readyz` checks storage availability and returns `503` with `Retry-After: 2` when storage is unavailable.

---

## Limits

| What | Limit |
|---|---|
| Attempts per code | 5, then the code is destroyed |
| Requests per IP | 300 per minute |
| Body size | 64 KiB |
| Code lifetime | 5 minutes |

The per-code limit matters more than the per-IP one: switching addresses does
not help, which is what makes brute force pointless.

There is no separate limit on code creation: hundreds of devices may share one
external address (carrier CGNAT, a dormitory), and an hourly cap would cut off
some users.

---

## What to send

Inside the ciphertext — JSON:

```json
{
  "v": 1,
  "type": "subscription",
  "url": "https://example.com/sub",
  "name": "My Provider"
}
```

The `ct` field is `nonce ‖ ciphertext ‖ tag` in one piece — the `combined`
layout from CryptoKit, which libsodium reads directly. There is no separate
`nonce` field.

Send the **subscription link, not an expanded config**: the TV will fetch it
itself and get the current server list. That is orders of magnitude smaller and
always up to date.

---

## Cryptography

For compatibility with the app the parameters must match byte for byte.

| Parameter | Value |
|---|---|
| Group | Ristretto255 |
| Protocol | CPace |
| Encryption | ChaCha20-Poly1305 |
| Key derivation | HKDF-SHA256 |
| Code alphabet | `ABCDEFGHJKLMNPQRSTUVWXYZ23456789` (no `I`, `O`, `0`, `1`) |

```
generator = ristretto255_from_hash( SHA-512(dsi ‖ code ‖ sid) )
scalar    = ristretto255_scalar_reduce( 64 random bytes )
Y         = ristretto255_scalarmult( scalar, generator )
K         = ristretto255_scalarmult( scalar, Y_peer )
key       = HKDF-SHA256( K ‖ min(Ya,Yb) ‖ max(Ya,Yb), salt=sid, info=dsi, 32 )
dsi       = "CPace255-INCY-TVRELAY-v1"
```

Points are sorted lexicographically so both sides hash them in the same order
without negotiating who goes "first".

Test vector for verifying an implementation:

```
generator("TESTCODE", sid = 000102…0f) =
def51453cb5cfdb7d78e667cf7575060841474e063f5e39ea28f14fd9340042f
```

Libraries: **libsodium** (iOS/tvOS — `swift-sodium`), **lazysodium**
(Android — `com.goterl:lazysodium-android`). Ristretto255 is available in both
without hand-written bindings.

!!! tip "Verify compatibility with a test"
    A key mismatch between platforms means the transfer simply will not work.
    Check the test vector above — that is faster than debugging
    "it won't decrypt".

---

## Example: Python bot

For a Python implementation, use libsodium bindings that expose Ristretto255. PyNaCl lacks those bindings. Check the test vector above and use the [Node.js example](#example-nodejs-bot) as a reference for the requests and ciphertext format.

---

## Example: Node.js bot

```js
import sodium from 'libsodium-wrappers-sumo';
import { createHash, hkdfSync, randomBytes, createCipheriv } from 'node:crypto';

const BASE = 'https://check.incytv.com';
const DSI = Buffer.from('CPace255-INCY-TVRELAY-v1');

const b64e = (b) => Buffer.from(b).toString('base64url');
const b64d = (s) => Buffer.from(s, 'base64url');

export async function sendSubscription(code, url, name) {
  await sodium.ready;

  // 1. TV parameters (one attempt — the per-code limit is 5).
  const r = await fetch(`${BASE}/pair/${code}`);
  if (r.status === 404) throw new Error('code not found or expired');
  if (r.status === 429) {
    const { error } = await r.json().catch(() => ({}));
    throw new Error(error === 'too_many_attempts'
      ? 'get a fresh code from the TV'
      : 'too many requests, try again later');
  }
  if (!r.ok) throw new Error(`relay returned ${r.status}`);
  const { sid: sidB64, ya: yaB64 } = await r.json();
  const sid = b64d(sidB64); const ya = b64d(yaB64);

  // 2. The shared key is derived on the devices, not on the server.
  const generator = sodium.crypto_core_ristretto255_from_hash(
    createHash('sha512').update(Buffer.concat([DSI, Buffer.from(code), sid])).digest(),
  );
  const scalar = sodium.crypto_core_ristretto255_scalar_random();
  const yb = sodium.crypto_scalarmult_ristretto255(scalar, generator);
  const shared = sodium.crypto_scalarmult_ristretto255(scalar, ya);

  // Lexicographic point order — identical on both sides.
  const [lo, hi] = [Buffer.from(ya), Buffer.from(yb)].sort(Buffer.compare);
  const key = Buffer.from(hkdfSync(
    'sha256', Buffer.concat([Buffer.from(shared), lo, hi]), sid, DSI, 32,
  ));

  // 3. Encrypt and send.
  const payload = Buffer.from(JSON.stringify(
    { v: 1, type: 'subscription', url, name },
  ));
  const nonce = randomBytes(12);
  const cipher = createCipheriv('chacha20-poly1305', key, nonce, { authTagLength: 16 });
  // The nonce occupies the first 12 bytes of ct.
  const ct = Buffer.concat([
    nonce, cipher.update(payload), cipher.final(), cipher.getAuthTag(),
  ]);

  const resp = await fetch(`${BASE}/pair/${code}/send`, {
    method: 'POST',
    headers: { 'content-type': 'application/json' },
    body: JSON.stringify({ yb: b64e(yb), ct: b64e(ct) }),
  });
  if (resp.status === 409) throw new Error('already sent to this code');
  if (!resp.ok) throw new Error(`relay returned ${resp.status}`);
}
```

Dependency: `libsodium-wrappers-sumo` (the regular `libsodium-wrappers` build
does not include Ristretto255 functions).

---

## Common errors

**`404` on every request.** The code expired — it lives 5 minutes. Ask the user
to reopen the add-subscription screen on the TV.

**`429` when reading parameters.** Get a fresh code from the TV for `too_many_attempts`. Back off between requests for `rate_limited`.

**TV says "invalid code".** The MAC did not match: either the code was mistyped,
or your crypto implementation diverges. Check the test vector.

**`409` when sending.** A subscription was already sent to this code — it is
one-shot.

**Empty `204` from `/result`.** That is normal: the sender has not posted yet.
Repeat the request; the connection is held for up to 30 seconds.

**`503` from `/result`.** Wait for the `Retry-After` delay and retry while the code is valid. If the transfer times out, start a new session with a fresh code.

---

## Running your own relay

The server stores nothing persistent, so it is easy to self-host:

```bash
git clone https://github.com/INCY-DEV/incy-tv-relay
cd incy-tv-relay
npm install
REDIS_URL=redis://localhost:6379 npm start
```

Local development requires Node.js 22 and Redis. The repository includes a `Dockerfile` and a Docker Compose configuration.

The app uses `check.incytv.com` by default; your own relay address is set in the
build configuration.
