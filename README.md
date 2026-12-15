# Shopify Profit Calculator

**Know your true profit per order — fees, ads, shipping, returns and COD included.**

A free, single-file web tool by **Issam — ZedKa Automation** (Shopify & AI automation for e-commerce). No build step, no dependencies: open `index.html` or visit the live demo.

## What it calculates

- **Profit per placed order** and **profit margin %**
- **Monthly profit** after fixed costs (Shopify plan, apps, tools)
- **Break-even ROAS** and **maximum CPA** before you lose money
- **Orders needed** per month to cover fixed costs
- **Cost breakdown** bars + table (product, packaging, platform/payment fees, shipping, COD fees, return shipping, ads)
- **CPA sensitivity chart** — profit at every ad cost, with your current position marked
- **Delivery-rate scenarios** (pessimistic / current / optimistic) — the biggest lever for COD stores
- **CSV report download** and one-click summary copy

## Inputs

Selling price, currency (MAD/USD/EUR/AED/GBP), product cost, packaging, discount, orders/month, Shopify/platform fee %, payment gateway % + fixed fee, shipping paid vs charged, COD fee, delivery success rate %, return rate % + return shipping, ad CPA, monthly fixed costs.

## Presets

- **COD store (Morocco)** — cash on delivery, 65% delivery rate, MAD
- **Dropshipping (US/EU)** — card payments, gateway fees, USD
- **Jewellery store** — high ticket, low volume, AED

## How the math works (per placed order)

- Revenue kept = (discounted price + shipping charged) × delivery rate × (1 − return rate)
- Product + packaging are only counted on orders that stay sold (refused/returned stock comes back)
- Shipping is paid on **every** shipped order, including refusals
- COD fee applies to delivered orders; return shipping to returned ones
- Fees apply to kept revenue; ads (CPA) apply to every placed order
- Max CPA = profit before ads · Break-even ROAS = customer total ÷ max CPA

## Tech

Vanilla HTML/CSS/JavaScript, canvas chart, responsive down to small phones (no horizontal overflow). Estimates only — confirm with real invoices and ad data.

## Author

Issam — ZedKa Automation · [Portfolio](https://issamzedka.github.io/issam-services/) · [GitHub](https://github.com/IssamZedKa)
