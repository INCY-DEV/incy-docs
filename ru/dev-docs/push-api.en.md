# Push notification API

The API sends push notifications to your subscribers from your own service or bot: personal messages by HWID and broadcasts to all devices. Delivery, history and statistics are the same as for [notifications sent from the panel](provider-notifications.md).

You need an active [Enterprise](premium-billing.md#enterprise) plan and at least one verified domain.

---

## Key

Create a key in the [panel](https://web.incy-panel.com/settings): **Settings → Push notification API**.

- Creating or replacing a key is confirmed with a code from your authenticator app, or with your panel password if 2FA is not connected.
- The key is shown once, so save it right away.
- Only one key is active. Once you replace it, the previous one stops working immediately.
- You can revoke a key without confirmation.

!!! warning "The key can message all your subscribers"
    Keep it only on your server. Do not put it in apps, websites or public repositories. If it leaks, replace or revoke it in the settings.

Send the key with every request:

```
Authorization: Bearer incy_…
```

---

## Methods

Base URL: `https://web.incy-panel.com`

| Method | Path | What it does |
| --- | --- | --- |
| `POST` | `/api/v1/notifications` | [Sends a notification](#sending) |
| `GET` | `/api/v1/notifications/{id}` | [Shows the result](#result) |
| `GET` | `/api/v1/notifications` | [Returns the history](#history) |
| `DELETE` | `/api/v1/notifications/{id}` | [Cancels a notification](#cancelling) that a moderator has not reviewed yet |

---

## Sending

`POST /api/v1/notifications`

There are two ways to send a notification:

- **Broadcast** (`broadcast`): to all devices or by a [filter](#the-broadcast-filter), like the panel form. No HWIDs needed, and no limit on the number of recipients.
- **Personal message** (`hwids`): to specific devices, up to 100 HWIDs per request. For more, send several requests.

Example of a personal message:

=== "curl"

    ```bash
    curl -X POST https://web.incy-panel.com/api/v1/notifications \
      -H "Authorization: Bearer $INCY_API_KEY" \
      -H "Content-Type: application/json" \
      -H "Idempotency-Key: expiry-2027-01-15-batch-1" \
      -d '{
        "title": "Your subscription is ending",
        "body": "3 days left. Renew to keep your access.",
        "url": "https://example.com/renew",
        "urlButtonName": "Renew",
        "hwids": ["A1B2C3D4-0000-0000-0000-000000000001", "A1B2C3D4-0000-0000-0000-000000000002"]
      }'
    ```

=== "Python"

    ```python
    import os
    import requests

    response = requests.post(
        "https://web.incy-panel.com/api/v1/notifications",
        headers={
            "Authorization": f"Bearer {os.environ['INCY_API_KEY']}",
            "Idempotency-Key": "expiry-2027-01-15-batch-1",
        },
        json={
            "title": "Your subscription is ending",
            "body": "3 days left. Renew to keep your access.",
            "hwids": ["A1B2C3D4-0000-0000-0000-000000000001"],
        },
        timeout=30,
    )
    print(response.status_code, response.json())
    ```

=== "Node.js"

    ```js
    const response = await fetch('https://web.incy-panel.com/api/v1/notifications', {
      method: 'POST',
      headers: {
        Authorization: `Bearer ${process.env.INCY_API_KEY}`,
        'Content-Type': 'application/json',
        'Idempotency-Key': 'expiry-2027-01-15-batch-1'
      },
      body: JSON.stringify({
        title: 'Your subscription is ending',
        body: '3 days left. Renew to keep your access.',
        hwids: ['A1B2C3D4-0000-0000-0000-000000000001']
      })
    });
    console.log(response.status, await response.json());
    ```

### Headers

| Header | Required | Description |
| --- | :---: | --- |
| `Authorization` | yes | `Bearer` and your key |
| `Content-Type` | yes | `application/json`. A request with an HTML form type, such as `curl -d` without this header, gets a plain-text `403` instead of JSON |
| `Idempotency-Key` | no, but recommended | Your request number: 8–128 Latin letters, digits, `_` or `-`. [Prevents double sending](#retrying-a-request) |

### Request fields

| Field | Type | Required | Description |
| --- | --- | :---: | --- |
| `title` | string | yes | Title, up to 100 characters |
| `body` | string | yes | Text, up to 500 characters |
| `hwids` | string[] | one of the two | Recipients' [HWIDs](hwid.md), from 1 to 100. Letter case does not matter, duplicates are removed |
| `broadcast` | object | one of the two | A broadcast with a [filter](#the-broadcast-filter) and no limit on recipients. `{}` means everyone |
| `url` | string | no | Button link, up to 2048 characters. It can also open an app: `tg://`, `incy://` |
| `urlButtonName` | string | no | Button label, up to 50 characters. Only together with `url` |
| `image` | string | no | Image link, `https://` or `http://`, up to 2048 characters |
| `forceTimer` | integer | no | Forced display mode, as in the panel: how many seconds the notification cannot be closed in the app, from 1 to 10. Default: 0, normal mode |

The total request size is limited too. If the `hwids` or `domains` list does not fit together with long links, you get `INVALID_REQUEST` that says what to shorten.

Send either `hwids` or `broadcast`. Sending both or neither returns an error.

An unknown field also returns an error, and nothing is sent. This way a typo cannot turn a personal message into a broadcast to everyone.

### The `broadcast` filter

The filters are the same as in the panel form. All fields are optional. A device gets the notification if it matches every condition you set.

| Field | Type | Description |
| --- | --- | --- |
| `platform` | string | `all` (default), `ios`, `android`, `windows`, `macos`, `linux` |
| `region` | string[] | Device languages, from 1 to 50 values, for example `["ru", "en"]` |
| `domains` | string[] | Your verified domains, from 1 to 50, for example `["example.com", "example.org"]`. Without it, the broadcast covers all of them |
| `activeDays` | integer | Only devices seen in the last N days, from 1 to 365 |
| `appVersion` | string | [App versions](#app-versions): a list, ranges and bounds, up to 200 characters |

A broadcast to iPhone and iPad users seen in the last month:

```json
{
  "title": "New servers",
  "body": "Finland is now available.",
  "broadcast": { "platform": "ios", "activeDays": 30 }
}
```

A broadcast on two domains to devices with old app versions:

```json
{
  "title": "Update the app",
  "body": "The new version fixes connection issues.",
  "broadcast": {
    "domains": ["example.com", "example.org"],
    "platform": "android",
    "appVersion": "<=3.9.9, 4.0.0-4.0.7"
  }
}
```

Leave out the filter fields you do not need: `null` returns an error.

### App versions

List conditions in `appVersion`, separated by commas. A device matches if at least one of them is met. That is why an interval is written with a hyphen: `>=4.0.0, <=4.0.7` would cover every version, so this filter returns an error.

| Value | Matching versions |
| --- | --- |
| `4.0.8` | Only 4.0.8 |
| `4.0.0-4.0.7` | From 4.0.0 to 4.0.7, inclusive |
| `>=4.0.8` | 4.0.8 and newer |
| `<=3.9.9` | 3.9.9 and older |
| `3.9.9, 4.0.0-4.0.7` | 3.9.9 and everything from 4.0.0 to 4.0.7 |

Versions are compared as numbers, so 4.0.10 is newer than 4.0.8. Missing parts count as zeros: `4.0` means 4.0.0. Version numbers differ between platforms, so set `platform` together with `appVersion`.

The app version field in the panel accepts the same syntax.

### Response

Code `202` means the notification is accepted. Delivery runs in the background; use a [separate request](#result) to see how it went.

```json
{
  "success": true,
  "id": "nt_4f1c…",
  "status": "accepted",
  "duplicate": false,
  "accepted": 1,
  "unreachable": [
    { "hwid": "A1B2C3D4-0000-0000-0000-000000000002", "reason": "not_found" }
  ]
}
```

| Field | Type | Description |
| --- | --- | --- |
| `id` | string | Notification number. Use it to get the result or cancel |
| `status` | string | `accepted`: being sent. `pending`: waiting for a [moderator](#moderation) |
| `duplicate` | boolean | `true` if this notification was already accepted. It is not sent again, and `status` holds the state of the earlier one, including `rejected`, `cancelled` or `failed` |
| `accepted` | integer | How many HWIDs we are sending to. Only when sending by `hwids` |
| `unreachable` | object[] | Who cannot be reached and why. Only when sending by `hwids` |

Reasons in `unreachable`:

| `reason` | Meaning | Counts toward the limit |
| --- | --- | :---: |
| `not_found` | No such device on your domains | yes |
| `no_push_token` | Notifications are not allowed on the device | yes |
| `invalid` | The string does not look like an HWID | no |

Remove these devices from your next requests. If none of the devices can be reached, you get the `NO_REACHABLE_DEVICES` error. If none of the strings looks like a HWID, you get `INVALID_REQUEST`.

---

## Retrying a request

If the response was lost, repeat the request with the same `Idempotency-Key` and the same content. A second notification is not sent, the limit is not charged, and the response has the same `id` and `"duplicate": true`.

- A new notification needs a new `Idempotency-Key`.
- The same key with different content returns `409`.
- Always send `Idempotency-Key` with broadcasts: without it, a retry after a dropped connection may be sent twice.

The same notification to the same recipients counts as a duplicate for 10 minutes, even with a new `Idempotency-Key`. If the earlier one is still waiting for a moderator, it counts until their decision. If the earlier one ended as `failed` or `empty`, send it again with a new `Idempotency-Key`, no need to wait.

---

## Moderation

On Enterprise, notifications go out right away, without review. INCY can turn on review for an individual account. The response then has `"status": "pending"`, and the notification is sent after approval. Up to 20 notifications can wait for review at a time.

---

## Result

`GET /api/v1/notifications/{id}`

```json
{
  "success": true,
  "id": "nt_4f1c…",
  "status": "delivered",
  "reason": null,
  "comment": null,
  "delivered": 1,
  "failed": 0,
  "createdAt": "2027-01-15T09:00:00.000+00:00",
  "title": "Your subscription is ending",
  "body": "3 days left. Renew to keep your access."
}
```

| Field | Type | Description |
| --- | --- | --- |
| `status` | string | State, see below |
| `reason` | string \| null | Reason code if sending failed or its outcome is unknown |
| `comment` | string \| null | Moderator's comment |
| `delivered` | integer | How many recipients the notification was handed over to. It does not confirm that it was shown on screen |
| `failed` | integer | How many recipients could not be served |
| `createdAt` | string | When the notification was created, UTC |

| `status` | Meaning |
| --- | --- |
| `pending` | Waiting for a moderator |
| `sending` | Being sent |
| `delivered` | Sent. If a `reason` comes with it, the broadcast may not have reached everyone |
| `failed` | Could not be sent, see `reason` |
| `empty` | Nobody to send to, see `reason` |
| `rejected` | Rejected by a moderator, the reason is in `comment` |
| `cancelled` | Cancelled before review |
| `retention` | A subscription reminder set up in the panel. The app shows it by itself |

| `reason` | Meaning |
| --- | --- |
| `no_domains` | No matching verified domain |
| `no_devices` | No device matched the filter |
| `hwid_not_found` | No devices with these HWIDs |
| `no_tokens` | Notifications are not allowed on any of the devices |
| `push_failed` | The push service did not accept the notification |
| `interrupted` | Sending was interrupted several times and stopped |
| `too_old` | Sending did not finish in time, and the notification is no longer relevant |
| `unconfirmed` | Sent, but the number of recipients is unknown. Comes with `delivered` |
| `error` | Another error |

A large broadcast takes several minutes. Check the result no more than once every 10 seconds.

---

## History

`GET /api/v1/notifications?limit=20&after=nt_4f1c…`

Returns notifications from newest to oldest, including those sent from the panel.

| Parameter | Description |
| --- | --- |
| `limit` | How many to return, from 1 to 100. Default: 20 |
| `after` | The `id` to continue after. Take it from the `next` field |

```json
{ "success": true, "notifications": [ … ], "next": "nt_9a07…" }
```

Each notification has the same fields as in the [result](#result). When `next` is `null`, you have reached the end.

---

## Cancelling

`DELETE /api/v1/notifications/{id}`

Cancels a notification that a moderator has not reviewed yet. A sent notification cannot be cancelled: you get `409 NOT_CANCELLABLE`.

```json
{ "success": true, "id": "nt_4f1c…", "status": "cancelled" }
```

---

## Limits

Limits grow with the number of your devices. Your exact values are shown in the panel settings next to the key.

| What | Limit | Example: 200,000 devices |
| --- | --- | --- |
| Requests per minute | 300 | 300 |
| Recipients per broadcast | Unlimited | 200,000 |
| HWIDs per personal message | 100 | 100 |
| Sends by HWID per hour | Number of devices, at least 10,000 | 200,000 |
| Sends by HWID per day | Three times the number of devices, at least 50,000 | 600,000 |
| Broadcasts per hour | 30 | 30 |
| Broadcasts per day | 100 | 100 |

- Every HWID in a request counts as one send. For the same text, one request with 100 HWIDs is better than a hundred requests.
- Hours and days are counted in UTC.
- Sending by HWID from the panel counts toward the same limit.
- Broadcasts of one provider go out one after another. If 100 notifications are already waiting, you get `QUEUE_FULL`.

---

## Errors

```json
{
  "success": false,
  "code": "QUOTA_EXCEEDED",
  "error": "Limit reached: 30 broadcasts per hour",
  "quota": "broadcasts",
  "limit": 30,
  "retryAfter": 840
}
```

Rely on `code`: the `error` text may change. After `429` and `503`, retry in `retryAfter` seconds. The `Retry-After` header has the same number.

| HTTP | `code` | What to do |
| --- | --- | --- |
| 400 | `INVALID_REQUEST` | Fix the field named in `field` |
| 400 | `UNKNOWN_DOMAIN` | Remove the domains listed in the response's `domains`, or verify them in the panel. Nothing was sent |
| 401 | `INVALID_KEY` | Check the key |
| 403 | `ENTERPRISE_REQUIRED` | You need an active Enterprise plan |
| 404 | `NOT_FOUND` | You have no such notification |
| 409 | `IDEMPOTENCY_CONFLICT` | This `Idempotency-Key` is taken by different content, use a new one |
| 409 | `NOT_CANCELLABLE` | The notification is already sent or rejected |
| 422 | `NO_REACHABLE_DEVICES` | None of the devices can get a push, see `unreachable` for reasons |
| 429 | `RATE_LIMITED` | More than 300 requests a minute |
| 429 | `QUOTA_EXCEEDED` | The hourly or daily limit is used up: `quota` and `limit` say which one |
| 429 | `QUEUE_FULL` | Wait until your earlier notifications are sent |
| 429 | `MODERATION_QUEUE_FULL` | Wait until a moderator reviews your earlier notifications |
| 429 | `TOO_MANY_BAD_KEYS` | Too many requests with a wrong key. Check the key and wait a minute |
| 503 | `UNAVAILABLE` | Temporary failure. Retry with the same `Idempotency-Key` |

A plain-text `403` instead of JSON means the request did not reach the API:

- **`Cross-site POST form submissions are forbidden`**: add the `Content-Type: application/json` header.
- **`error code: 1010`**: the site's protection blocks clients with a default `User-Agent`, such as `urllib` in Python. Set your own `User-Agent`, for example `my-vpn-bot/1.0`.
