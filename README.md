# AI Subscription Price Tracker

Automated price-comparison tools for AI subscriptions and VPN services.

Daily crawlers collect official pricing and third-party channel quotes across 40+ services, verify each quote against the seller page (total price, period, stock, checkout fees, activation method, warranty and risk), and track price history with alerts when a verified new low appears.

Built to answer one question: what is the real, verified lowest monthly cost — and can you actually buy it at that price?

## What it does
- Crawls official pricing pages and public third-party channels on a daily schedule
- Groups quotes by standard product; only current, in-stock quotes count toward the lowest price
- Shows seller-page totals with period, fees, stock and check time; monthly averages are secondary
- Labels activation risk: quotes that require handing over account passwords or 2FA secrets are flagged high-risk and excluded from clean-low rankings
- Combines AI subscription + VPN costs into one verified monthly total

## Stack
Scheduled crawlers, structured price extraction, seller-page verification, and a mobile-first comparison dashboard.
