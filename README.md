# AI Subscription Price Tracker

**Most "cheap AI subscription" listings hide the real price. This tracker ranks only quotes confirmed in stock on the daily board, re-checks each group's low anchor on the seller page, and labels fees, warranty and risk — so the lowest price shown is one you can actually buy.**

## What it does

- Tracks official prices and third-party low-price channels for 27 AI subscriptions (ChatGPT, Claude, Gemini, Grok, Perplexity, and more), refreshed daily.
- Every quote carries its verification time, stock, fees, delivery method, warranty terms, and a risk label. Prices are timestamped snapshots, not promises.
- **Sold-out and delisted quotes retire automatically.** A quote not re-verified within 48 hours stops counting as "confirmed."
- **Group-low anchors are re-checked on the seller page.** If stock can't be confirmed, the quote leaves the clean-low ranking.
- **Banned shops stay banned.** A ban registry blocks aggregator re-entry under variant seller names.
- Quotes that require handing over your password, 2FA secret, or session cookie are flagged high-risk and excluded from clean-low conclusions. Abnormally low prices are flagged as suspected bait or scams.


## Today's board lows (2026-12-18)

Snapshot from the daily board refresh at 2026-12-18 08:02 Beijing time. Lowest confirmed own-account quote per standard group from the daily board snapshot (fee-inclusive quotes rank ahead of fee-undisclosed ones; no-warranty/drop-risk and conditional-renewal listings excluded); high-risk, credential-requiring, shared/seat and seller-owned-account offers are excluded. Prices are timestamped snapshots, not promises — re-verify the checkout total before paying. Full dataset: [`data/prices.json`](data/prices.json) / [`data/prices.csv`](data/prices.csv). Verification rules: [`docs/verification-rules.md`](docs/verification-rules.md).

| Group | Total (CNY) | Period | Monthly equiv. (CNY) | Fee-inclusive monthly | Account type | Risk | Checked at (UTC) |
|---|---:|---:|---:|---:|---|---|---|
| ChatGPT Go · 自有账号代充 | 26.00 | 1 mo | 26.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| ChatGPT Plus · 卡密 | 78.00 | 1 mo | 78.00 | undisclosed | 卡密 | 中 | 2026-12-18T00:02:26.928Z |
| ChatGPT Plus · 自有账号代充 | 107.00 | 1 mo | 109.94 | 109.94 | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| ChatGPT Plus 半价 · 自有账号代充 | 56.00 | 1 mo | 56.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| ChatGPT Plus 年卡 · 自有账号代充 | 1220.00 | 12 mo | 101.67 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| ChatGPT Pro 20X · 自有账号代充 | 960.00 | 1 mo | 960.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| ChatGPT Pro 50X · 自有账号代充 | 2900.00 | 1 mo | 2900.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| ChatGPT Pro 5X · 自有账号代充 | 589.98 | 1 mo | 589.98 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Claude Max 20X · 自有账号代充 | 1400.00 | 1 mo | 1400.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Claude Max 5X · 自有账号代充 | 720.00 | 1 mo | 720.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Claude Pro · 自有账号代充 | 128.00 | 1 mo | 128.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Google AI · Gemini Plus · 自有账号代充 | 69.00 | 6 mo | 11.50 | 11.50 | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Google AI · Gemini Pro 3个月 · 自有账号代充 | 27.00 | 3 mo | 9.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Google AI · Gemini Pro · 自有账号代充 | 105.00 | 1 mo | 107.84 | 107.84 | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Google AI · Gemini Ultra 20X · 自有账号代充 | 1100.00 | 1 mo | 1100.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Google AI · Gemini Ultra 5X · 自有账号代充 | 480.00 | 1 mo | 480.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Grok Plus · 自有账号代充 | 51.00 | 1 mo | 51.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Grok Premium · 自有账号代充 | 115.00 | 1 mo | 115.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Grok Super · 自有账号代充 | 50.00 | 0.23 mo | 214.29 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Grok Ultra/Heavy · 自有账号代充 | 700.00 | 1 mo | 700.00 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |
| Notion AI Premium · 自有账号代充 | 40.09 | 2 mo | 20.05 | undisclosed | 自有账号代充 | 中 | 2026-12-18T00:02:26.928Z |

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
