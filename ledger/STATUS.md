# Receipts Ledger — Weekly Digest

_Last updated: 2026-11-30_

## New charges this run
I searched `label:Receipts newer_than:8d` and found 5 threads with 5 messages. All 5 are new; none was already in the ledger.

- **Xfinity ...6337**: the statement for **$40.80** arrived 11/27. AutoPay is scheduled for **12/19**. That's down from $113.90 (see Flags).
- **Xfinity billing-date notice**: the account isn't named, but it matches ...6337. The new bill date is 11/26 and payment is due 12/19, so AutoPay moves from about the 15th to about the 19th.
- **Canva Pro**: charged **$15.90** on 11/28 to Amex ...3011. Same price as before.
- **Apple Valley Waste**: invoice #0007275207 for **$254.48**, dated 11/29. It's up $3.38 (+1.3%) from $251.10, which is normal variation. Confirm the auto-pay cleared.
- **Unreadable receipt** (message 1a218a0dbd97a38e, about 11/27): Gmail withheld it because it may be an automated Anthropic account email. It is probably the Claude Pro renewal, expected at $21.40. It's logged with no amount, and Claude Pro stays at its last confirmed $21.40.

## Current confirmed monthly recurring total: **$640.82/mo**
That's down $73.10 from $713.92, because Xfinity ...6337 went from $113.90 to $40.80. The $40.80 is probably a prorated bill from the switch to the new plan. If the new $80/mo plan (about $80.90 with tax) is the steady state, the real run-rate is about **$680.82/mo**. That's still below last week's total, but not by the full $73.

Still not counted: Xfinity Mobile (about $59.99/mo, first bill not seen yet), Petti Pest Control (about $53 per visit), QR Code Generator Pro (billing cycle not confirmed), and quarterly Apple Valley Waste.

## Flags
1. **Price change: Xfinity ...6337 dropped from $113.90 to $40.80 (−$73.10, −64.2%)**, with AutoPay on 12/19. This is most likely the result of the 11/04 plan change (Internet 300 at $80/mo, add-ons cancelled) plus credits. Check the bill online to confirm it's a credit or proration and not a missed service. Expect about $80.90 next month.

There are no new vendors, duplicate subscriptions, duplicate charges, or paused-project charges (the paused list is empty).

- Still open: Xfinity Mobile's first recurring bill, QR Code Generator Pro's billing cycle, Pool Pals invoice #1511 ($498.20, no new reminder), and Potomac Edison AutoPay for both properties, due today, 11/30 ($249.11 + $169.43).

## Vendors tracked

| Vendor | Category | Billing cycle | Last known charge | Status |
|---|---|---|---|---|
| PriceLabs | Software subscription | Monthly | $39.20 · 2026-11-03 | active, stable |
| Canva Pro | Software subscription | Monthly | $15.90 · 2026-11-28 | active, stable |
| Breezeway | Software subscription | Monthly | $49.98 · 2026-11-05 | active, stable |
| Xfinity (...4222) | Utility | Monthly | $55.00 · 2026-11-17 statement, AutoPay 12/08 (date moved from ~4th) | active, stable |
| Xfinity (...6337) | Utility | Monthly | $40.80 · 2026-11-27 statement, AutoPay 12/19 (was $113.90; date moved from ~15th) | active, **price change (down)**, likely prorated |
| Apple Valley Waste | Utility | Quarterly | $254.48 · 2026-11-29 (invoice #0007275207) | active, price steady (+1.3%) |
| QR Code Generator Pro | Software subscription | Unknown | $119.88 · 2026-08-05 | new, unconfirmed |
| Pool Pals, LLC | Service | Irregular | $498.20 · 2026-09-21 (13th reminder; invoice #1511 · 2026-08-18) | active, frequently overdue |
| Petti Pest Control | Service | Irregular | $53.00 · 2026-11-19 invoice #376051, 704 Valley View (first amount read from PDF) | active |
| Booking.com (host invoices) | Platform commission | Irregular | amount unknown · 2026-11-06 (2 invoices: #1668343033, #1668356650) | active, 2 listings |
| Potomac Edison (...6615, 1030 Shannondale) | Utility | Monthly | $249.11 · 2026-11-04 (statement, due 11/30; was $179.70) | active, usage-based |
| Potomac Edison (...8822, 704 Valley View) | Utility | Monthly | $169.43 · 2026-11-04 (statement, due 11/30; was $152.76) | active, usage-based |
| Anthropic (Claude Pro) | Software subscription | Monthly | $21.40 · 2026-10-26 (11/27 receipt unreadable) | active, confirmed recurring |
| Xfinity Mobile | Mobile service | Monthly (est. $59.99/mo) | $44.33 · 2026-11-11 one-time (iPad installment + tax) | NEW, first bill pending |

Full history and machine-readable detail: `ledger/vendors.json`.
Paused-project list: `ledger/paused_projects.json`.
Process this file is generated from: `ledger/RUNBOOK.md`.
