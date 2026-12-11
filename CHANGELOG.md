# Changelog

Each version of the Your Local Florist plugin. The newest is first; the version
is the one in `plugin/.claude-plugin/plugin.json`, and each is released as the
tag `vX.Y.Z`.

## 0.2.0 — 2026-12-11

- New reports: best-selling arrangements (`top_products`), busiest days and
  hours (`busiest_times`), orders coming up (`upcoming_orders`), deliveries per
  driver (`driver_deliveries`), delivery costs (`delivery_costs`) and low stock
  (`low_stock`).
- "How did we do last month?" now answers for that month against the month
  before (`sales_overview` with dates used to report the current month).
- The guide says which report to use for each, and how to answer "how is the
  shop doing?".

## 0.1.0 — 2026-12-11

- First release: connects Claude to your shop on Your Local Florist, read-only
  (`https://mcp.yourlocalflorist.app/mcp`).
- `shop-reports`: which report answers which question — sales for a period,
  revenue by day/week/month, where orders come from, deliveries by ZIP, past
  BloomNet periods, finding an order, what needs attention today.
