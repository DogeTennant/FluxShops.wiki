# PlaceholderAPI

FluxShops registers a PlaceholderAPI expansion automatically if PlaceholderAPI is installed. All placeholders use the `fluxshops_` prefix.

---

## Player Placeholders

These require a player context (e.g. scoreboards, tab lists, per-player displays).

| Placeholder | Description |
|---|---|
| `%fluxshops_shop_count%` | Number of shops the player currently owns |
| `%fluxshops_shop_limit%` | The player's shop limit (`∞` if unlimited) |
| `%fluxshops_total_revenue%` | Lifetime revenue earned across all their shops |
| `%fluxshops_total_sales%` | Total number of completed sales across all their shops |
| `%fluxshops_low_stock_count%` | Number of their shops currently at or below the low-stock threshold |

`total_revenue` and `total_sales` are cached for 30 seconds to avoid hitting the database on every scoreboard refresh.

---

## Global Placeholders

These do not require a player context.

| Placeholder | Description |
|---|---|
| `%fluxshops_total_shops%` | Total number of shops on the server |

---

## Per-Shop Placeholders

Replace `<id>` with the numeric shop ID (currently only visible in the database).

| Placeholder | Description |
|---|---|
| `%fluxshops_shop_stock_<id>%` | Current virtual stock of that shop |
| `%fluxshops_shop_name_<id>%` | Item display name of that shop |
| `%fluxshops_shop_on_sale_<id>%` | `true` or `false` - whether an active sale is running |
| `%fluxshops_shop_price_<id>%` | Effective sell price of that shop (sale-adjusted if on sale) |
