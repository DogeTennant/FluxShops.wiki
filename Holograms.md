# Holograms

FluxShops uses Paper's native `TextDisplay` and `ItemDisplay` entities for shop holograms. They are proximity-based - only visible to players within the configured range - and animate continuously when visible.

---

## What's Shown

Each hologram consists of:
- A **text display** showing the item name, price(s), owner name, and stock count
- An **item display** showing a rotating, bobbing 3D model of the shop item

The exact content is configurable. Admin shops can optionally hide their stock count.

---

## Configuration

```yaml
holograms:
  enabled: true
  view-distance: 3.0       # Horizontal radius in blocks
  text-height: 1.8         # Height of the text above the chest
  item-height: 1.2         # Height of the item display above the chest
  rotation-speed: 3.0      # Degrees per tick the item rotates
  show-price: true         # Show the price line
  show-owner: true         # Show the owner name / admin shop label
  split-price-lines: false # Show buy and sell prices on separate lines
```

`view-distance` uses horizontal distance only (XZ plane), with a vertical cap of `view-distance × 2` to handle multi-floor builds without showing holograms from 50 blocks above.

---

## Animations

```yaml
animations:
  chest-open: true    # Play chest-opening animation when a player enters range
  chest-sound: false  # Play the chest sound effect with the animation
```

---

## Stale Entity Cleanup

On startup, FluxShops scans all loaded chunks for any `TextDisplay` or `ItemDisplay` entities tagged with the `fluxshops_hologram` persistent data key and removes them before spawning fresh ones. This prevents duplicate holograms caused by unclean server shutdowns where entities were saved to disk before the plugin could despawn them.

---

## Performance Notes

Holograms are hidden from players outside range using `player.hideEntity()` / `player.showEntity()`. The entities always exist in the world - only their visibility per-player is toggled. This means the entity count on your server equals the number of active shops, regardless of how many players are online or where they are.

The rotation task runs every 2 ticks and only processes holograms that have at least one viewer, so idle holograms incur no per-tick cost beyond existing.