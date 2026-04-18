# Tax System

FluxShops includes an optional transaction tax system designed to help server economies combat inflation. When enabled, a percentage of every BUY transaction is withheld from the shop owner and voided - the money simply disappears from circulation.

---

## How It Works

Tax is applied only to **BUY transactions** (players purchasing from a shop). SELL transactions (players selling items to a BUY shop) are never taxed.

When a player buys from a shop, the full price is withdrawn from their balance. The tax amount is calculated, subtracted from the payout, and the remainder is deposited to the shop owner. The withheld portion is permanently removed from the economy.

---

## Priority Order

Tax rates follow a strict priority chain. The most specific rate always wins:

```
per-shop override  >  per-material rate  >  global rate
```

- **Global rate** - set in `config.yml` under `tax.rate` or under `/fs admin`. Applies to all shops unless overridden.
- **Per-material rate** - set in the admin GUI under `/fs admin → Per-Item Tax Rates`. Overrides the global rate for all shops selling that material.
- **Per-shop override** - set by right-clicking a shop in `/fs admin → Player Overview`. Overrides both the material and global rates for that specific shop only. Use "reset" to remove the override and fall back to the material/global rate.

When creating a shop, players are shown the applicable tax rate in the price-setting step so they know what to expect before confirming.

---

## Enabling Tax

In `config.yml`:

```yaml
tax:
  enabled: false   # Set to true to activate
  rate: 0.05       # 5% global rate (0.0–1.0 decimal)
```

Tax can also be toggled live from `/fs admin` without a reload - left-click the tax button to toggle, right-click to change the global rate.

---

## Managing Tax Rates

### Global rate
Toggle and adjust from `/fs admin`. Changes persist to `config.yml` immediately.

### Per-material rates
Open `/fs admin → Per-Item Tax Rates` (sunflower icon). Click **Add Rate**, type the material name (e.g. `DIAMOND`), then type the percentage. Click any existing entry to remove that material's override (the shop will fall back to the global rate). When choosing a material, you can also type "hand", which is useful for items such as mending or other specific enchantment books or potions. Materials with only min/max price limits and no tax rate do not appear here.

### Per-shop overrides
Open `/fs admin → Player Overview`, find the player, then **right-click** any shop icon. Type a percentage to set a custom rate, or type `reset` to remove the override.

---

## Admin Shops

Admin shops are **never taxed**, regardless of any configured rates.