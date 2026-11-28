# Premium Billing

Buy, renew and manage INCY Premium as a provider.

## Overview

Premium unlocks additional provider panel and INCY integration features. In [Billing](https://web.incy-panel.com/billing), you can see your plan, the price of a new order, your expiry date and payment history.

## Pricing

| Parameter | Value |
| --- | --- |
| Base rate | $0.06 per device per month |
| Minimum purchase | 100 devices |
| Standard panel range | Up to 10,000 devices. The order form shows the range available to your account. |

The order total depends on the selected term, device limit and your account's rate. Review the total before confirming.

### Billing periods

| Term | Discount |
| --- | --- |
| 1 month | — |
| 3 months | 3% |
| 6 months | 8% |

### Enterprise

Providers with more than 10,000 devices can get individual rates and priority support. Contact [premium@incy.cc](mailto:premium@incy.cc).

## Payment methods

<span id="sbp-overpay"></span><span id="cryptocurrency-heleket"></span>

| Method | How it works |
| --- | --- |
| SBP via Kassai | The panel calculates the amount in rubles. Complete payment on the SBP page. |
| Cryptocurrency via Payred | The invoice is in USD. Payred shows the available currencies and networks. |
| Auction balance | Uses the available [auction balance](auction.md#balance) of the same linked Telegram account. |

The form shows the methods available for your order. You can pay by SBP or cryptocurrency in the browser after signing in to the provider panel. The Mini App may open the external payment page in your browser. After payment, return to Billing and check your history. Include the invoice number when contacting [support](https://t.me/incydvp) about a payment.

## Account linking

1. Sign in and open [Billing](https://web.incy-panel.com/billing).
2. Select **Link Telegram** in the Telegram section.
3. Follow the link to [@incyhelperbot](https://t.me/incyhelperbot) and confirm the connection. Return to Billing to check the link status.

Linking gives the provider panel access to your auction balance and enables Telegram notifications. The Mini App uses a four-digit PIN to open your provider account. It prompts you to create one on first use. After linking Telegram, you can also set or change the PIN in the panel's security settings.

When Premium is active and Telegram is linked, the bot adds a Premium group invitation to the payment receipt or linking confirmation. The **Premium group** button in the bot's private menu opens the group directly.

## Managing a subscription

### Renewal

Choose a term in Billing and pay for the order. For an active subscription, the purchased period extends the current expiry date. For an expired subscription, the new term starts when the payment is activated.

### Buying more devices

With an active fixed-term plan and a device limit, choose the upgrade option, enter the number of extra devices and review the new limit. The price is prorated for the remaining term. The expiry date stays the same.

```text
upgrade cost = extra devices × monthly rate per device × (remaining term / 30 days)
```

For plans with individual terms, the panel shows the available actions and asks you to confirm a new limit where required.

### Expiration notifications

The bot sends expiry reminders to your linked Telegram account. The up-to-date expiry date is available in Billing.

## Web panel: billing page

- **Premium** — current plan, purchases, renewals, device upgrades and payment history.
- **Auction** — [rounds, bids, balance and deadline verification](auction.md).
- **Telegram** — link or unlink your Telegram account.

## Referral program

In the [Referral program](https://web.incy-panel.com/referral), you can copy a browser or Telegram invitation, check commission activity and request a withdrawal. The panel shows the terms and minimum withdrawal amount for your account.

## Administration

### Via the Telegram bot

The `/admin` command opens administrative tools, including provider records and individual billing terms.

### Via the web panel

The [provider list](https://web.incy-panel.com/admin/providers) lets administrators review pricing, Premium status and expiry, the device limit, the last payment and the Telegram link.
