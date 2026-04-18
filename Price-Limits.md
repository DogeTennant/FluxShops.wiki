# Price Limits

Price limits let server admins set minimum and maximum prices per material, enforced at shop creation and every time a price is changed. This prevents price gouging and price dumping without requiring admins to manually review every shop.

---

## Setting Limits

Open `/fs admin → Price Limits` (gold ingot icon). Click **Add Limit**, then follow the prompts:

1. **Material name** - e.g. `DIAMOND`, `NETHERITE_INGOT`, `hand`
2. **Minimum price** - type a number, or `none` to skip
3. **Maximum price** - type a number, or `none` to skip

You can set any combination - min only, max only, or both. Existing entries are shown in the list with their current values. Click any entry to remove it entirely.

---

## Enforcement

Limits are enforced **per unit** - the price is divided by the lot size before checking. This prevents a player from setting a $1 price for a 64-item lot (effectively $0.015/item) to circumvent a minimum.

**Example:** Diamond has a minimum of $5.00 per item. A player tries to sell a lot of 32 diamonds for $100 total ($3.125/item). This is rejected because $3.125 < $5.00.

Limits apply at:
- Shop creation (the creation GUI will reject out-of-range prices)
- Price changes in the manage GUI
- Sale application - a sale can never push the effective price below the minimum

---

## Price Limits vs. Tax Rates

The Price Limits GUI (`/fs admin → Price Limits`) handles min/max prices. The **Per-Item Tax Rates** GUI (`/fs admin → Per-Item Tax Rates`) handles only tax rates and only shows materials that have a tax rate set. Both GUIs write to the same underlying `price-limits.yml` file - they are two views of the same data.

---

## Storage

Limits are stored in `plugins/FluxShops/price-limits.yml`. This file is managed automatically - you can edit it manually, but changes require a `/fs reload` to take effect. The admin GUIs write changes immediately without a reload.