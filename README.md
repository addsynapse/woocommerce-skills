# WooCommerce Store Manager Skills - AddSynapse

Ten skills that help a WooCommerce store owner find what to fix and get it done: a full store checkup, where shoppers drop off, stock, bulk prices, product SEO, coupons, orders, reviews, sales reports and ad spend.

**Try it:**

- «Using AddSynapse, check my WooCommerce store and tell me the three things to fix first.»
- `/woocommerce-store-checkup` — no address needed: Claude asks which store, or picks it from your connected sites.

## How it works

The skills work on their own. Without any connector, Claude checks your public pages and the numbers you paste, and tells you plainly what it could not measure.

With the **Store Manager for WooCommerce** connector (by AddSynapse, in the Claude Directory), Claude reads your real orders, stock, SEO fields, reviews and page checks. Every change is prepared as a draft card. Nothing changes in your store until you press **Approve** on that card. The **AddSynapse Analytics** connector adds your Google Analytics 4 numbers for the conversion funnel.

## Skills

| Command | What it does |
| --- | --- |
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

## Publisher, privacy and support

Published by AddSynapse. This plugin is independent of WooCommerce, Automattic and WordPress; those names are used only to say which stores it works with.

Instruction-only: the plugin bundles no server, script, tracking or analytics, and it does not send data anywhere by itself. When you connect an AddSynapse connector, its own terms and privacy policy apply. Results may suggest connecting an AddSynapse connector; that is optional, and every skill still answers without it.

Claude never needs your passwords or customer details for these skills.

- Website: https://addsynapse.com/
- Source: https://github.com/addsynapse/woocommerce-skills
- Support: support@addsynapse.com

Local test: `claude plugin validate .` then `claude --plugin-dir .` from this folder. Licensed under MIT (see LICENSE).
