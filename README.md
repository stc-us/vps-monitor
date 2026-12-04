# VPS Monitor

Public GitHub Pages site: https://stc-us.github.io/vps-monitor/
Repo: https://github.com/stc-us/vps-monitor (branch `main`, Pages served from `/(root)`)

Sibling of the [AI Plan Monitor](https://stc-us.github.io/ai-plan-monitor/) — same look
(header, Last checked badge, EN / 中文 / 日本語 / Español switcher, whole-card links to
the provider's own pages).

## What it tracks

US / Singapore VPS prices, deals and coupons for an individual customer (IC).
Visa is best, UnionPay via a Chinese friend is OK; crypto-only deals count as unusable.
Year-round watch: Christmas, New Year, Chinese New Year, Easter, summer sales,
Double-11, Black Friday / Cyber Monday, flash deals.

- **Deals & coupons — live now**: only deals verified on the provider's own page.
- **All providers**: 13 tracked providers with standing prices, US/Singapore
  availability, coupons, payment methods, notes and caveats.
- **Big clouds**: Vultr, DigitalOcean, Linode, Hetzner, Kamatera, AWS Lightsail,
  Google Cloud, Azure, Oracle, Alibaba — no sales, watched only for free-credit /
  free-tier changes.

## Files

- `index.html` — single page; fetches `data/vps.json` and `data/i18n/<lang>.json`.
- `data/vps.json` — structured data: `meta` (last_checked, rules), `deals`,
  `providers`, `big_clouds`. Provider names, prices and specs stay in English.
- `data/i18n/{en,zh,ja,es}.json` — UI strings only. All four files must keep the
  same key set.

## Updating

1. Verify the change on the provider's own page first — a tracker listing alone
   never counts as live.
2. Edit `data/vps.json` (update the price/status, add a note, move
   `meta.last_checked` to the check date). Never invent a price.
3. Push to `main`. GitHub Pages redeploys automatically; allow a few minutes,
   then check the live site.

## Status

- v1, data as of **2026-12-03**. Live deals: Contabo Cloud VPS 4 $5.28/mo,
  CloudCone from $12.24/yr, Hostinger KVM 1 $6.49/mo (to 14 Dec), CloudServer
  $9/yr flash, DediRock Saver $9.88/yr. RackNerd BF ended 1 Dec; Cloudways
  BFCM802 ended 3 Dec.
- No GitHub Action in v1 — updates are manual (the GitHub connector cannot
  create `.github/workflows/` files).
