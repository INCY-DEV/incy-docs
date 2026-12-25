# Provider Push Notifications

Providers with active Premium can send push notifications to subscribers. Messages go through INCY moderation by default. Messages skip moderation if the provider is on the [Enterprise](premium-billing.md#enterprise) plan and INCY has not turned on review for the account, if INCY has authorized the provider separately, or if they are tests on the provider's own devices with an [admin HWID](admin-hwids.md).

On Enterprise, you can also send notifications from your own service: [Push notification API](push-api.md).

---

## Notification lifecycle

1. **Creation.** The provider clicks "Send" in the panel. The notification receives status `pending`, or `approved` if auto-approved.
2. **Moderation.** The notification goes through INCY moderation: "Approve" or "Reject with comment".
3. **Fan-out.** On approval, the server selects devices by `targetSegment`, queues the push and records the notification for clients to pick up when they sync.
4. **Statuses.** The provider sees the status and the `deliveredCount` / `failedCount` counters in the panel.

### Record statuses

| Status       | Meaning                                                             |
|--------------|---------------------------------------------------------------------|
| `pending`    | Awaiting moderation                                                 |
| `approved`   | Approved. Fan-out can still be running in the background           |
| `rejected`   | Rejected by a moderator. `moderatorComment` contains the reason     |
| `cancelled`  | Provider cancelled before approval. Fan-out was not performed       |
| `failed`     | Approved, but fan-out failed (no verified domains / FCM error)      |

---

## Sending: notification fields

| Field           | Type      | Required | Description                                                 |
|-----------------|-----------|:--------:|-------------------------------------------------------------|
| `title`         | `string`  | yes      | Title, ≤ 100 characters                                     |
| `body`          | `string`  | yes      | Text, ≤ 500 characters                                      |
| `image`         | `string?` | no       | URL of a large image (shown in the expanded push)           |
| `url`           | `string?` | no       | URL for the button / tap on the notification                |
| `urlButtonName` | `string?` | no       | Button label. Defaults to "Open"                            |
| `forceTimer`    | `number?` | no       | Enterprise-only: show a modal dialog for N seconds (1-10)   |
| `targetSegment` | `object?` | no       | Targeting parameters (below)                                |

The panel sends `POST /api/notifications/send` with an `Idempotency-Key`. Retrying with the same key and parameters returns the existing record. Reusing the key with different parameters returns `409`. Submitting the same notification with a new key returns the existing record while it awaits moderation or for 10 minutes after creation. If the earlier one failed, a new notification is created.

### Targeting (`targetSegment`)

| Field        | Type        | Description                                                              |
|--------------|-------------|--------------------------------------------------------------------------|
| `platform`   | `string`    | `all` \| `ios` \| `android` \| `linux` \| `windows` \| `macos`           |
| `region`     | `string[]?` | Device locale in lowercase (e.g. `["ru", "en"]`)                       |
| `domain`     | `string?`   | One or several provider domains, separated by commas. Without it: all domains |
| `activeDays` | `number?`   | Only devices apparently active within the last N days                    |
| `appVersion` | `string?`   | Versions, ranges and bounds separated by commas, e.g. `"3.9.9, 4.0.0-4.0.7, >=4.0.8"`. [Syntax](push-api.md#app-versions) |
| `hwid`       | `string?`   | A specific HWID. Enables [admin-HWID auto-approve](#auto-approve-via-admin-hwid) |

When HWID is specified, the server looks up device records by full HWID or its SHA-256 hash across the provider's verified domains. Other segment filters do not apply in this mode. Without HWID, filters combine with logical **AND**. The domain filter narrows delivery to the selected domains whose hashes are among the provider's verified hashes. If none matches, the scope includes all the provider's verified domains.

### Delivery

- **Android / iOS** receive push via FCM / APNs when the device has a registered delivery channel.
- **Desktop** picks up the text, link, button, image, and timer on its next sync.

### Limitations

- Only for the provider's verified domains.
- Only with an active Premium plan.
- The panel blocks notification sends above the [provider operation threshold](premium-api.md#plans).
- `forceTimer` > 0 works only on the Enterprise plan.

---

## Auto-approve via admin HWID

When the full `targetSegment.hwid` exactly matches an `adminHwids` entry for one of the provider's verified domains, the notification is approved automatically and delivery starts immediately.

Details: [admin-hwids.md](admin-hwids.md).

For accounts allowed to send without moderation, including Enterprise accounts without review turned on, delivery runs in the background.

---

## Cancelling a fan-out

While the status is `pending`, the provider can cancel the notification in the panel. As a result:

- The status changes to `cancelled`.
- If the moderator decides to "Approve" at that moment, the bot gets the response "Provider cancelled the fan-out" and FCM is not performed.

Cancellation is available only in the `pending` status.

---

## Audit

Notification history in the panel shows:

| Field               | Description                                               |
|---------------------|-----------------------------------------------------------|
| `providerId`        | Provider UID                                              |
| `sentAt`            | When the notification was created                        |
| `moderatorComment`  | Rejection text (for `rejected`)                          |
| `autoApproved`      | `true` if moderation was bypassed                        |
| `cancelledAt`       | For `cancelled` — when the provider cancelled            |
| `cancelledBy`       | Source of cancellation (currently only `"provider"`)     |
| `deliveredCount`    | Recipients accepted for push and devices with a notification recorded for sync |
| `failedCount`       | Failures to queue push or record a notification for sync   |

These counts describe server-side delivery. They do not confirm that a user has seen the notification.
