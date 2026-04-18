# Shop Browser & Expiry

## Shop Browser (`/fs list`)

The shop browser shows every shop on the server that is currently listed. Players can search, sort, and filter to find exactly what they're looking for.

### Controls

| Button | Function |
|---|---|
| Search (compass) | Filter by owner name or item name |
| Sort | Cycle through: Newest, Cheapest, Most Stock, A→Z |
| Type filter | Cycle through: All, Buying only, Selling only |

When filtering by owner name, if the input is an exact match for a player who has played on the server, their player head is shown as the filter icon.

### What's Visible

Only shops with `listed_in_browser = true` appear. Shops are hidden from the browser in two ways:

- **Manual** - the owner toggles "Listed in Browser" off in their shop's manage GUI. This is tracked separately as `manually_unlisted` and is respected by the expiry system.
- **Automatic (expiry)** - see below.

---

## Shop Expiry

To keep the browser clean, FluxShops can automatically hide shops that have been out of stock for too long.

### How It Works

Every 5 minutes, FluxShops checks all SELL-type shops. If a shop's stock has been empty for longer than the configured number of days, it is hidden from `/fs list` automatically. No message is sent to the owner.

When the owner restocks the shop (deposits items via the stock management GUI), the shop is automatically restored to the browser - **unless** the owner had manually hidden it beforehand. The `manuallyUnlisted` flag preserves their explicit intent.

### Configuration

```yaml
shop-expiry:
  days: 3   # Set to 0 to disable automatic expiry entirely
```

### Behavior Summary

| Scenario | Listed in browser? |
|---|---|
| Shop has stock | ✅ Yes (unless manually hidden) |
| Shop empty, within expiry window | ✅ Yes |
| Shop empty, expiry window exceeded | ❌ No (auto-hidden) |
| Owner restocks auto-hidden shop | ✅ Yes (restored automatically) |
| Owner manually hides shop | ❌ No |
| Owner restocks manually-hidden shop | ❌ No (manual intent preserved) |
| Admin shop | Always follows the listed toggle - no auto-expiry |