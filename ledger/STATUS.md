# Receipts Ledger — Weekly Digest

_Last updated: 2026-12-07_

```
NEW CHARGES THIS WEEK
I searched label:Receipts newer_than:8d and found 8 messages. 6 are new. 1 was already in the ledger (Apple Valley Waste). 1 was the self-sent November STR Summary, which isn't a vendor charge, so I skipped it.

- PriceLabs: charged $39.20 on 12/03 (invoice 2026-INV235098-3035750). Same price as last month.
- Petti Pest Control, 1030 Shannondale: $53.00 on 12/04 (order #386990, payment on file). Same rate as 704 Valley View.
- Booking.com commission for November, read from the PDF invoices. Both will be auto-debited by 12/19:
  - Iconic Chalet (1030): $182.71 on $1,015.08 room sales
  - Stone Cabin (704): $255.32 on $1,418.48 room sales
  - Together that's $438.03, about 18%. Your STR Summary has these November commission rows with no amount, so you can fill them in now.
- Xfinity order confirmation (11/30): internet is upgraded to Gigabit at $110.00/mo plus about $0.90 tax. This is a plan change, not a charge yet (see Flags).

CURRENT MONTHLY BURN: $640.82/mo (unchanged)
This is the latest charge for each active monthly vendor: PriceLabs, Canva, Breezeway, Xfinity ...4222, Xfinity ...6337 ($40.80 prorated bill), Potomac Edison x2, and Claude Pro.
Once the new Xfinity plan bills at about $110.90, the run-rate will be about $710.92/mo.
Not counted:
- Xfinity Mobile (about $59.99/mo, first bill still pending)
- Petti ($53 per visit per property)
- Booking.com commissions
- Apple Valley Waste (quarterly)
- QR Code Generator Pro
- Pool Pals

FLAGS
1. Price change (upcoming), Xfinity internet, probably ...6337: the 11/30 order moves the plan from Internet 300 at $80/mo to Gigabit at $110/mo. That's +$30/mo (+37.5%), so expect about $110.90/mo instead of about $80.90. The email doesn't show the account number. If you didn't mean to upgrade, check the order in your Xfinity account.

There are no new vendors, duplicate subscriptions, duplicate charges, or paused-project charges (the paused list is empty). The two $53 Petti charges are for different properties, so they aren't duplicates.

STILL OPEN
- Xfinity Mobile first recurring bill
- QR Code Generator Pro billing cycle
- Pool Pals invoice #1511 ($498.20)
- Xfinity ...4222 AutoPay of $55.00 is due 12/08
```

## Vendors tracked

| Vendor | Category | Billing cycle | Last known charge | Status |
|---|---|---|---|---|
| PriceLabs | Software subscription | Monthly | $39.20 · 2026-12-03 | active, stable |
| Canva Pro | Software subscription | Monthly | $15.90 · 2026-11-28 | active, stable |
| Breezeway | Software subscription | Monthly | $49.98 · 2026-11-05 | active, stable |
| Xfinity (...4222) | Utility | Monthly | $55.00 · 2026-11-17 statement, AutoPay 12/08 (date moved from ~4th) | active, stable |
| Xfinity (...6337) | Utility | Monthly | $40.80 · 2026-11-27 statement, AutoPay 12/19 (was $113.90); 11/30 order → Gigabit $110/mo (~$110.90 expected) | active, **price change (up, pending)** |
| Apple Valley Waste | Utility | Quarterly | $254.48 · 2026-11-29 (invoice #0007275207) | active, price steady (+1.3%) |
| QR Code Generator Pro | Software subscription | Unknown | $119.88 · 2026-08-05 | new, unconfirmed |
| Pool Pals, LLC | Service | Irregular | $498.20 · 2026-09-21 (13th reminder; invoice #1511 · 2026-08-18) | active, frequently overdue |
| Petti Pest Control | Service | Irregular | $53.00 · 2026-12-04 order #386990, 1030 Shannondale (also $53.00 · 2026-11-19, 704 Valley View) | active, stable |
| Booking.com (host invoices) | Platform commission | Irregular | $182.71 (1030) + $255.32 (704) · 2026-12-06, Nov commission, debited by 12/19 | active, 2 listings, ~18% |
| Potomac Edison (...6615, 1030 Shannondale) | Utility | Monthly | $249.11 · 2026-11-04 (statement, due 11/30; was $179.70) | active, usage-based |
| Potomac Edison (...8822, 704 Valley View) | Utility | Monthly | $169.43 · 2026-11-04 (statement, due 11/30; was $152.76) | active, usage-based |
| Anthropic (Claude Pro) | Software subscription | Monthly | $21.40 · 2026-10-26 (11/27 receipt unreadable) | active, confirmed recurring |
| Xfinity Mobile | Mobile service | Monthly (est. $59.99/mo) | $44.33 · 2026-11-11 one-time (iPad installment + tax) | NEW, first bill pending |

Full history and machine-readable detail: `ledger/vendors.json`.
Paused-project list: `ledger/paused_projects.json`.
Process this file is generated from: `ledger/RUNBOOK.md`.
