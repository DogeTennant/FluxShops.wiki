# Storage & Migration

FluxShops supports SQLite and MySQL. SQLite is the default and requires no setup. MySQL is recommended for networks or servers that already run a database.

---

## Configuration

```yaml
storage:
  type: sqlite   # "sqlite" or "mysql"
  table-prefix: ""  # Optional prefix, e.g. "fs_"

  mysql:
    host: localhost
    port: 3306
    database: fluxshops
    username: root
    password: ""
    pool-size: 10
    connection-timeout: 30000
    max-lifetime: 1800000
```

Changes to `storage.type` require a server restart (not just `/fs reload`).

---

## Migrating SQLite → MySQL

1. Configure the `mysql` block in `config.yml` with your database credentials
2. Run `/fs migrate confirm` (requires `fluxshops.migrate`)
3. The migration copies all shops, transactions, price history, blacklist entries, co-owners, and player preferences to MySQL
4. Change `storage.type` to `mysql` in `config.yml`
5. Restart the server

The migration does not delete your SQLite file. If anything goes wrong, you can switch back to `sqlite` and restart.

---

## Schema

FluxShops manages its own schema and runs migrations automatically on startup. You never need to run SQL manually. New columns added in updates are applied via `PRAGMA table_info` checks (SQLite) or `ADD COLUMN IF NOT EXISTS` (MySQL) - existing data is never dropped.

### Tables

| Table | Contents |
|---|---|
| `shops` | All shop data including location, item, prices, stock, tax rate, sale, expiry |
| `transactions` | Every completed buy/sell with amount, price, and tax withheld |
| `price_history` | Price and lot-size change log per shop |
| `shop_blacklist` | Per-shop and per-owner blacklist entries |
| `shop_coowners` | Co-owner relationships with share percentages |
| `player_prefs` | Per-player preferences (currently: purchase notification toggle) |

The table prefix from `storage.table-prefix` is prepended to all table names.
