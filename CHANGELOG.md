# Changelog

## 1.1.1

- Wording cleanup in the README and changelog so they describe the plugin in plain terms. No change to what the skills do.

## 1.1.0

- Includes the AddSynapse connector (the same service as the Store Manager for WooCommerce connector). Sign-in through AddSynapse; no keys in the plugin.
- New skill `addsynapse-setup`: connects the AddSynapse account and the store step by step, then gives the three things to fix first from the store's own data, and optionally offers Google Analytics, Search Console, Google Ads or Meta Ads once.
- The other ten skills send the owner to `/addsynapse-setup` when the connector or a store is not connected, and use `addsynapse_list_sites` (older name `list_sites`).
- README: what data the plugin now sends.

## 1.0.0

- Ten WooCommerce skills: store checkup, conversion funnel, stock check, bulk prices, product SEO, coupons, orders, reviews, sales report, ads check.
- Instruction-only. Each skill works from public pages and pasted numbers, and uses the Store Manager for WooCommerce connector (read tools, then a draft card the owner approves) when it is connected.
