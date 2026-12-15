# Store Skills for WooCommerce

Set up AddSynapse for your WooCommerce store and get the three things to fix first. Eleven skills help a WooCommerce store owner find what to fix and get it done: a guided setup, a full store checkup, where shoppers drop off, stock, bulk prices, product SEO, coupons, orders, reviews, sales reports and ad spend.

**Try it:**

- «Using AddSynapse, check my WooCommerce store and tell me the three things to fix first.»
- `/addsynapse-setup` — Claude guides you step by step: your free AddSynapse account, then your store, then a first answer from your own numbers.

## How it works

1. Add the plugin. Open its **Connectors** tab and press **Connect**. A page by AddSynapse opens: create your free account or sign in, then press **Allow**.
2. Type `/addsynapse-setup`. Claude asks for your store's address and gives you one link. On your own store you press **Approve**, then type done.
3. Claude reads your real orders, stock and SEO and tells you the three things to fix first. Every change is prepared as a draft card. Nothing changes in your store until you press **Approve** on that card.
4. Optional: connect Google Analytics, Search Console, Google Ads or Meta Ads from the same chat. Google Ads changes are also prepared as cards you approve.

Without the connector, the skills still work from your public pages and the numbers you paste, and say plainly what they could not measure.

## Skills

| Command | What it does |
| --- | --- |
| `/addsynapse-setup` | Connect your AddSynapse account and your store, then get the three things to fix first. |
| `/woocommerce-store-checkup` | Full checkup: the few changes most likely to bring more sales, ranked, with evidence. |
| `/woocommerce-conversion-funnel` | Where shoppers drop off between visit, product, cart, checkout and purchase; one fix to test. |
| `/woocommerce-stock-check` | Best sellers out of stock or running low, and a reorder list. |
| `/woocommerce-bulk-prices` | Raise, lower, round or put on sale many prices at once, variations included. |
| `/woocommerce-product-seo` | SEO titles, meta descriptions and product texts for Rank Math or Yoast SEO. |
| `/woocommerce-coupons` | Coupons and free shipping that still make a profit, with a break-even check. |
| `/woocommerce-orders` | Orders that need attention: failed payments, stuck orders, refunds. |
| `/woocommerce-reviews` | Reviews to approve or mark as spam, and polite replies to low ratings. |
| `/woocommerce-sales-report` | Revenue, orders, best and worst products, and what changed. |
| `/woocommerce-ads-check` | Whether Google Ads or Meta ads bring orders that pay for the spend. |

## What data it sends

This plugin includes one connector: the AddSynapse MCP server at `https://api.addsynapse.com/mcp` (the same server as the **Store Manager for WooCommerce** connector). You sign in through AddSynapse's own page; the plugin contains no keys or passwords.

When you connect it, Claude sends your requests to AddSynapse, and AddSynapse reads from your store the data each answer needs: products, prices, stock, SEO fields, sales totals, and, for the orders and reviews skills, orders and reviews, which can include customer names and emails. If you connect Google Analytics, Search Console, Google Ads or Meta Ads, AddSynapse reads those reports too. Changes to your store or your Google Ads happen only when you press **Approve** on a card. AddSynapse's privacy policy and terms apply: https://addsynapse.com/privacy and https://addsynapse.com/terms.

The skills never ask for your passwords or customer details.

## Publisher and support

Published by AddSynapse. This plugin is independent of WooCommerce, Automattic and WordPress; those names are used only to say which stores it works with.

- Website: https://addsynapse.com/
- Source: https://github.com/addsynapse/woocommerce-skills
- Support: support@addsynapse.com

Local test: `claude plugin validate .` then `claude --plugin-dir .` from this folder. Licensed under MIT (see LICENSE).
