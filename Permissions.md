# Permissions

## Admin Permissions

| Permission | Description | Default |
|---|---|---|
| `fluxshops.admin` | Access to all admin commands, `/fs admin` GUI, and admin bypasses | op |
| `fluxshops.reload` | `/fs reload` - reload config and language files | op |
| `fluxshops.migrate` | `/fs migrate confirm` - SQLite → MySQL migration | op |
| `fluxshops.language` | `/fs language` - switch active language file | op |
| `fluxshops.shop.admin` | Toggle admin shop mode on any shop | op |
| `fluxshops.shop.bypass` | Bypass WorldGuard `fluxshops-create` restrictions | op |
| `fluxshops.shop.transfer.admin` | Transfer any player's shop to another player | op |

---

## Player Permissions

| Permission | Description | Default |
|---|---|---|
| `fluxshops.shop.create` | Create a chest shop | true |
| `fluxshops.shop.delete` | Delete own shops | true |
| `fluxshops.shop.list` | Open `/fs list` | op |
| `fluxshops.shop.teleport` | Teleport to a shop from the browser | op |

---

## Shop Limit Permissions

| Permission | Description |
|---|---|
| `fluxshops.shops.unlimited` | No shop limit - overrides all other limits |
| `fluxshops.shops.<N>` | Allows the player to own up to N shops (e.g. `fluxshops.shops.10`) |

**Priority:** `fluxshops.shops.unlimited` → `fluxshops.shops.<N>` (highest N wins if multiple are assigned) → `shops.max-shops` in config

If `max-shops` is `-1` in config, all players are unlimited unless a per-player limit is applied via permission.