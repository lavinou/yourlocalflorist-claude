---
name: shop-reports
description: Run a flower shop's reports from Your Local Florist — sales for a period, revenue by week or month, best-selling arrangements, busiest days and hours, orders coming up, deliveries per driver, delivery costs, low stock, where orders come from, deliveries by ZIP code, past-period BloomNet reports, finding an order, or what needs attention today. Use whenever someone asks about their shop's orders, sales, products, deliveries, staff or stock.
---

# Shop reports with Your Local Florist

The `yourlocalflorist` connection reads one shop, as one person, and can only
read: it never changes an order. If its tools are missing or answer that you are
not signed in, tell the person to connect it (in Claude Code: `/mcp`, pick
`yourlocalflorist`, sign in; in Claude: the connector on the plugin's page).

## Start every report with `whoami`

It gives the shop, the person's role and **today's date in the shop's time zone**.
Work out "last month", "this week", "Mother's Day week" from that date, not from
your own clock. Dates are `YYYY-MM-DD`; windows include both ends.

## Which tool answers what

| They ask | Use |
|---|---|
| How did we do last month / in a period? Up or down? | `sales_overview` with `start` and `end` (compares with the period before; a whole month with the month before) |
| How's this week / this month going so far? | `sales_overview` with no dates |
| Revenue by day / week / month, trends | `revenue_over_time` with `grain` |
| What sells? Most popular arrangement? | `top_products` (`state="lost"` for what gets cancelled) |
| Which days / hours are busiest? When do I need staff? | `busiest_times` |
| What's coming up this week? How busy is Saturday? | `upcoming_orders` (`days`) |
| How many deliveries did each driver do? Driver pay? | `driver_deliveries` |
| What does delivery cost us? | `delivery_costs` |
| What do I need to order? What's running low? | `low_stock` |
| Where do orders come from? Which florists send us the most? | `sales_by_source` |
| Which areas / ZIP codes do we deliver to most? Any we don't serve? | `zip_coverage` (`days` for "the last N days") |
| A past period they imported from BloomNet (e.g. last year's holiday) | `past_period_reports`, then `get_past_period_report` |
| Find an order (number, recipient, phone, address, ZIP, dates) | `search_orders`, then `get_order` for the full order |
| What needs someone in the shop today? | `today` |

A question that spans several of these — "how is the shop doing?" — is best
answered with `sales_overview` for last month, `top_products` and
`busiest_times` for the same month, and `upcoming_orders`, in that order.

**Basis matters for money.** `delivered` (default) counts revenue on the day it
was earned; `ordered` counts it on the day the order came in. For "how much did
we sell for Valentine's Day" use `delivered`; for "how many orders came in this
week" use `ordered`. Say which one you used.

`search_orders` returns 25 at a time with `has_more`; page through only when the
question needs every order. For counts and totals prefer the analytics tools,
which are exact, over adding up search results — never page through every
order to count products or days; `top_products` and `busiest_times` do it.

## Answering

- Lead with the answer in one sentence ("$18,420 delivered in November, up 12%
  on October"), then a short table if there is more than a couple of numbers.
- Money in dollars with cents only when it matters; percentages to whole numbers.
- Name the window and the basis you used.
- If a number looks odd (a ZIP the shop doesn't serve, a source that dropped to
  zero), point it out in one line; don't speculate beyond the data.
- If the person's role can't see something, the tool says so. Tell them to ask
  the shop's owner; don't try another tool to get around it.
- Recipient names, phones and addresses are customers' personal details: only
  show them when the person asked about specific orders.
