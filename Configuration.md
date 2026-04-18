# Configuration Reference

All configuration lives in `plugins/FluxShops/config.yml`. Changes to most sections take effect with `/fs reload`. Exceptions are noted below.

---

## storage

```yaml
storage:
  type: sqlite            # "sqlite" or "mysql". Requires restart to change.
  table-prefix: ""        # Prepended to all table names. Useful on shared databases.

  mysql:
    host: localhost
    port: 3306
    database: fluxshops
    username: root
    password: ""
    pool-size: 10                  # HikariCP max pool size
    connection-timeout: 30000      # ms before a connection attempt fails
    max-lifetime: 1800000          # ms before a connection is retired (30 min)
```

---

## language

```yaml
language: en_us    # Must match a file in plugins/FluxShops/translations/
```

---

## shops

```yaml
shops:
  max-shops: 5              # Default shop limit per player. -1 = unlimited.
  allow-buy-shops: true     # If false, players can only create SELL shops.
  teleport-cost: 0.0        # Cost to teleport to a shop from /fs list. 0 = free.
  shop-list-page-size: 45   # Shops per page in /fs list (max 45).
  transaction-log-page-size: 45
```

Per-player limits can be set with the `fluxshops.shops.<N>` permission (e.g. `fluxshops.shops.10`). The `fluxshops.shops.unlimited` permission removes the limit entirely. Permission-based limits override `max-shops`.

---

## holograms

```yaml
holograms:
  enabled: true
  view-distance: 3.0       # Horizontal range in blocks
  text-height: 1.8         # Text display height above chest
  item-height: 1.2         # Item display height above chest
  rotation-speed: 3.0      # Degrees added per tick
  show-price: true
  show-owner: true
  split-price-lines: false  # Separate lines for buy and sell price
```

---

## animations

```yaml
animations:
  chest-open: true     # Chest-opening lid animation on player approach
  chest-sound: false   # Sound effect with the animation
```

---

## economy

```yaml
economy:
  provider: auto    # "auto" (Treasury first, then Vault), "vault", or "treasury"
```

---

## worldguard

```yaml
worldguard:
  enabled: true    # Enables the "fluxshops-create" region flag
```

When enabled, admins can set `fluxshops-create deny` on a WorldGuard region to prevent shop creation there. Players with `fluxshops.shop.bypass` ignore this restriction.

---

## price-history

```yaml
price-history:
  enabled: true
  max-entries: 50    # Oldest entries are deleted when this limit is exceeded
```

---

## low-stock

```yaml
low-stock:
  enabled: true
  threshold-lots: 5          # Warn when remaining stock is ≤ N lots
  notify-interval-hours: 2   # Repeat notification interval while online
```

Players are notified on join (2 second delay) and periodically while online. Covers both owned shops and co-owned shops.

---

## shop-expiry

```yaml
shop-expiry:
  days: 3    # Days before an empty shop is auto-hidden from /fs list. 0 = disabled.
```

---

## tax

```yaml
tax:
  enabled: false    # Toggle live from /fs admin without reload
  rate: 0.05        # Global rate as decimal. 0.05 = 5%.
```

See [Tax System](Tax-System) for the full priority chain and per-material/per-shop overrides.

---

## command-aliases

```yaml
command-aliases: []    # e.g. [shop, market, store]
```

Additional command aliases beyond the built-in `/fs` and `/shops`. **Requires a server restart** to take effect (aliases are registered at startup).