# VPN Auction

A weekly auction for VPN service placements in the [@recommended_vpn](https://t.me/recommended_vpn) channel.

## Overview

Up to ten winners get a one-week ad placement. See standings, bids, balance and results in [Billing → Auction](https://web.incy-panel.com/billing?tab=auction).

## How it works

### For participants

1. Open the **Auction** tab in your browser or in the [@incyhelperbot](https://t.me/incyhelperbot) Mini App.
2. In a browser, sign in with Telegram or with a provider account that has Telegram linked in [Billing](premium-billing.md#account-linking). The Mini App uses the Telegram account that launched it and prompts for the provider PIN when required.
3. Save **Your ad** with a title, description and link.
4. Top up your balance and place a bid. You can also set up **Automatic bids**.
5. Save the round number and hash under **Deadline verification**.

### Auction cycle

| Stage | What happens |
| --- | --- |
| Monday | A new round opens. The deadline hash is available before bidding starts. |
| During the week | Participants bid and follow the standings in the web panel. |
| Sunday | Bidding closes at a hidden time between 20:00 and 22:00 Moscow time (17:00–19:00 UTC). |
| After closure | Winning ads are published in the channel. The web panel reveals the data needed to verify the deadline. |

## Bids

### Rules

- Each participant can have one active bid per round. Bids are in whole US dollars.
- Placing a bid reserves its amount from your balance. Raising it reserves the difference from your active bid.
- If you are displaced from the top ten, the reserved amount goes back to your auction balance.
- For a rejected bid, the web panel shows the reason and, when available, the next minimum bid and the attempt ID. See your recent attempts under **Bid attempts** and transactions under **Balance activity**.

### Top 10

Standings sort bids from highest to lowest. Ties are ordered by when bids were accepted. When all slots are taken, a new bid must exceed the lowest ranked bid. The web panel shows the required minimum.

### Automatic bids

Set your maximum bid and target place. Automatic bidding attempts to secure that place or higher within your limit and available balance. It follows the same admission rules as manual bids and stops when the round closes. Check the standings for your current place.

## Ads

| Field | Constraint |
| --- | --- |
| Title | 1–30 characters on one line |
| Description | 1–80 characters on one line |
| Link | HTTP, HTTPS or `t.me/…` |

Save your ad before placing your first bid. If the panel rejects the ad, correct the fields it identifies and save again.

## Results

### In the channel

After closure, [@recommended_vpn](https://t.me/recommended_vpn) publishes clickable ads for the winners. The first three places are marked with medals, and the others are numbered.

### During the auction

The web panel shows the round number, whether bidding is open and the current standings. Other participants' names are masked, and the panel marks your own bid.

## Deadline verification

1. While the round is open, go to **Deadline verification** and save the round number and SHA-256 hash. The exact deadline and verification value remain secret until the round closes.
2. Return to the section after closure. Open the round or look it up by number. The panel shows the closing time and verification value. Select **Verify hash** and compare the hash with your saved copy.
3. To calculate the hash independently, send `/auction_proof <round number>` to the bot in a private chat. Copy the entire verification string from its reply.

A separate random 32-byte value is generated for each round. The string is a compact JSON array with no spaces between fields. It contains the version `incy-auction-deadline-v1`, round number, UTC deadline with six fractional-second digits and the verification value encoded as lowercase hex. Compute SHA-256 of the exact UTF-8 string with no trailing newline.

```sh
printf '%s' 'PASTE_THE_VERIFICATION_STRING_HERE' | shasum -a 256
```

A match with the hash you saved before closing confirms that the revealed deadline matches the value committed in advance. Assessing the randomness of the draw requires separate evidence. Verification is available for rounds whose hash was available before closure.

## Balance

### Top-up

Under **Top up balance**, enter a whole-dollar amount of at least USD 5. Use **Payred** for cryptocurrency or **Kassai** for SBP payments in rubles. In the Mini App, select **Pay in browser**. Return to Telegram after paying. The panel refreshes automatically, and you can also select **Refresh**. Once credited, the top-up appears under **Balance activity**.

You can use the available balance to bid or [pay for Premium](premium-billing.md#payment-methods) when this auction account's Telegram account is linked to your provider account.

### Fund movement

| Operation | Balance |
| --- | --- |
| Confirmed top-up | Credit |
| Bid | Reserve the bid amount |
| Bid increase | Reserve the difference |
| Displaced from the top ten | Refund the reserved amount |
| Win | Final charge of the reserved amount |

## Notifications

[@incyhelperbot](https://t.me/incyhelperbot) sends updates about top-ups, displacement, refunds and results. For payment questions, send your invoice number to [support](https://t.me/incydvp). For bid questions, include the round number and the attempt ID from the web panel.

## Administration

Administrators manage the auction through **/admin** in the bot. For rounds with a published hash, the precommitted deadline is protected against changes and early closure.

## Who will see the ad

INCY users can open the [recommendations channel](https://t.me/recommended_vpn) from the app's server recommendations section.
