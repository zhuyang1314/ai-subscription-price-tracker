# AI Subscription Price Tracker

**Most "cheap AI subscription" listings hide the real price. This tracker checks every quote against the seller page — total price, stock, fees, warranty — and only ranks prices you can actually buy.**

## What it does

- Tracks official prices and third-party low-price channels for 27 AI subscriptions (ChatGPT, Claude, Gemini, Grok, Perplexity, and more), refreshed daily.
- Every quote carries its verification time, stock, fees, delivery method, warranty terms, and a risk label. Prices are timestamped snapshots, not promises.
- **Sold-out and delisted quotes retire automatically.** A quote not re-verified within 48 hours stops counting as "confirmed."
- **Group-low anchors are re-checked on the seller page.** If stock can't be confirmed, the quote leaves the clean-low ranking.
- **Banned shops stay banned.** A ban registry blocks aggregator re-entry under variant seller names.
- Quotes that require handing over your password, 2FA secret, or session cookie are flagged high-risk and excluded from clean-low conclusions. Abnormally low prices are flagged as suspected bait or scams.

## Why

The same ChatGPT Plus is listed from ¥16/month to ¥140+/month depending on what the listing hides: trial accounts dressed as subscriptions, fees added at checkout, activation codes that expire in 5 days, "300 billion tokens" that are a nominal cap rather than guaranteed quota. The only way to compare is to read the seller page and rank by the total cost you can actually pay.

## How verification works

1. Aggregator quotes are filtered by stock and freshness (48-hour retirement).
2. Each product group's lowest anchor is re-read on the seller's own page: total price, period, stock, fees, warranty.
3. Retired, unrechecked, and confirmed counts are reported every round; display times are unified to Beijing time.
4. List "starting prices" are labeled as cross-tier minimums (fee-inclusive monthly average), never presented as the recommended own-account tier.

## Boundaries

Price information and purchase links only. No account selling, no top-up reselling, no CDK or token resale, and no verification-code services. Every price shows when it was checked; re-verify on the seller's checkout page before paying.

## Status

Live and running daily as a personal price-comparison tool, maintained by zhuyang1314. Verification rules above are the current operating rules, including the ban registry and seller-page anchor re-checks added after a banned shop re-entered the rankings under a variant name.
