# Verification rules

These are the operating rules behind every price published by this tracker.
Prices are timestamped snapshots, not promises. Always re-verify the total on
the seller's checkout page before paying.

## Standard-product grouping

Quotes are grouped by standard product (service, tier, delivery/account type).
Only quotes in the same group are ranked against each other. A list
"starting price" is a cross-tier minimum (fee-inclusive monthly average where
known) and is never presented as the recommended own-account tier.

## Freshness and retirement

- Only quotes confirmed in the current refresh round and in stock count
  toward the lowest price. Stock 0 is not "confirmed".
- Sold-out or delisted quotes retire at the start of the next recheck round.
- A quote not re-verified within 48 hours loses its confirmed status and
  leaves the clean-low ranking.
- Card headline price is the seller-page total plus period; the monthly
  equivalent is secondary. Fees, stock and check time travel with the quote.
- Quotes whose checkout fee is undisclosed cannot beat a fee-inclusive quote
  for the clean low; they are labeled `undisclosed_on_board` in the dataset.

## Anchor re-checks

Each group's lowest-price anchor is re-read on the seller's own page every
round: total price, period, stock, fees and warranty. If the anchor page
cannot be read or stock cannot be confirmed, the quote is excluded from the
clean-low ranking for that round. Retired, unrechecked and confirmed counts
are reported every round. Display times are unified to Beijing time.

## Ban registry

Shops banned for violations (for example a shop removed by its platform)
are recorded in a ban registry. Their products cannot re-enter the rankings
under variant seller names through aggregators.

## Risk exclusions

- Quotes that require handing over your account password, 2FA secret, cookie
  or session credential count as handing over account control. They are
  flagged high-risk and excluded from clean-low conclusions.
- Seller-owned accounts (finished/shared/seat accounts) are flagged
  high-risk and excluded from clean lows: the account belongs to the seller,
  who can recover it, and your data lives in someone else's account.
- Abnormally low prices are flagged as suspected bait or scams and excluded.
- Nominal-quota offers (for example "300 billion tokens" that are a nominal
  cap, not guaranteed quota) must say so next to the price.
- Contradictory warranty claims downgrade a quote until confirmed.

## Boundaries

Price information only. No account selling, no top-up reselling, no CDK or
token resale, and no verification-code services. The public dataset omits
third-party seller links on purpose.
