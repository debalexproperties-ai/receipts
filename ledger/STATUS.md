# Receipts Ledger — Weekly Digest

_Last updated: 2026-12-14_

```
NEW CHARGES THIS WEEK
I searched label:Receipts newer_than:8d and found 5 messages in 4 threads. All 5 are new; none were already in the ledger.

- Breezeway: $49.98 paid 12/07 (receipt #2510-5181, Nov 1-30). Same as last month.
- Xfinity ...4222: AutoPay of $55.00 went through 12/09. Same as last month.
- Xfinity Mobile (new account ...2918): first monthly bill is $53.01, AutoPay on 12/29. That's under the $59.99/mo estimate from the November purchase; the deferred $20 tablet fee may still show up on a later bill.
- Potomac Edison, 704 Valley View (...8822): $382.58, AutoPay on 12/30 (was $169.43).
- Potomac Edison, 1030 Shannondale (...6615): $421.75, AutoPay on 12/30 (was $249.11).

CURRENT MONTHLY BURN: $1,079.62/mo (up from $640.82, +$438.80)
- +$385.79 comes from the two December electric bills.
- +$53.01 is Xfinity Mobile, now counted as an active monthly vendor.
Counted: PriceLabs, Canva, Breezeway, Xfinity ...4222, Xfinity ...6337 ($40.80 prorated bill), Potomac Edison x2, Claude Pro, Xfinity Mobile.
Once Xfinity ...6337 bills on the Gigabit plan (about $110.90), the run-rate will be about $1,149.72/mo.
Not counted: Petti ($53 per visit per property), Booking.com commissions, Apple Valley Waste (quarterly), QR Code Generator Pro, Pool Pals.

FLAGS
1. Electric usage spike, both properties. These are usage-based bills, not a rate change, but each is the largest on record for its account:
   - 704 Valley View: $169.43 -> $382.58 (+$213.15, +126%)
   - 1030 Shannondale: $249.11 -> $421.75 (+$172.64, +69%)
   Together that's $804.33 due by AutoPay on 12/30. Probably winter heating plus guest stays, but it's worth checking thermostat and hot tub settings between bookings.

No new vendors. Xfinity Mobile was already flagged as new on 11/11; this is its first regular bill.
No price changes on fixed-rate vendors.
No duplicate subscriptions or duplicate charges. Xfinity Mobile and Xfinity internet are separate services.
No paused-project charges (the paused list is empty).

STILL OPEN
- Xfinity ...6337: first bill on the Gigabit plan (the $40.80 AutoPay is due 12/19)
- Booking.com November commissions ($438.03) to be debited by 12/19
- QR Code Generator Pro billing cycle
- Pool Pals invoice #1511 ($498.20)
```

## Vendors tracked

| Vendor | Category | Billing cycle | Last known charge | Status |
|---|---|---|---|---|
| PriceLabs | Software subscription | Monthly | $39.20 · 2026-12-03 | active, stable |
| Canva Pro | Software subscription | Monthly | $15.90 · 2026-11-28 | active, stable |
| Breezeway | Software subscription | Monthly | $49.98 · 2026-12-07 | active, stable |
| Xfinity (...4222) | Utility | Monthly | $55.00 · 2026-12-09 AutoPay processed | active, stable |
| Xfinity (...6337) | Utility | Monthly | $40.80 · 2026-11-27 statement, AutoPay 12/19 (was $113.90); 11/30 order → Gigabit $110/mo (~$110.90 expected) | active, **price change (up, pending)** |
| Apple Valley Waste | Utility | Quarterly | $254.48 · 2026-11-29 (invoice #0007275207) | active, price steady (+1.3%) |
| QR Code Generator Pro | Software subscription | Unknown | $119.88 · 2026-08-05 | new, unconfirmed |
| Pool Pals, LLC | Service | Irregular | $498.20 · 2026-09-21 (13th reminder; invoice #1511 · 2026-08-18) | active, frequently overdue |
| Petti Pest Control | Service | Irregular | $53.00 · 2026-12-04 order #386990, 1030 Shannondale (also $53.00 · 2026-11-19, 704 Valley View) | active, stable |
| Booking.com (host invoices) | Platform commission | Irregular | $182.71 (1030) + $255.32 (704) · 2026-12-06, Nov commission, debited by 12/19 | active, 2 listings, ~18% |
| Potomac Edison (...6615, 1030 Shannondale) | Utility | Monthly | $421.75 · 2026-12-08 statement, AutoPay 12/30 (was $249.11) | active, usage-based, **usage spike +69%** |
| Potomac Edison (...8822, 704 Valley View) | Utility | Monthly | $382.58 · 2026-12-08 statement, AutoPay 12/30 (was $169.43) | active, usage-based, **usage spike +126%** |
| Anthropic (Claude Pro) | Software subscription | Monthly | $21.40 · 2026-10-26 (11/27 receipt unreadable) | active, confirmed recurring |
| Xfinity Mobile (...2918) | Mobile service | Monthly | $53.01 · 2026-12-09 first recurring bill, AutoPay 12/29 | active (promoted this week) |

Full history and machine-readable detail: `ledger/vendors.json`.
Paused-project list: `ledger/paused_projects.json`.
Process this file is generated from: `ledger/RUNBOOK.md`.
