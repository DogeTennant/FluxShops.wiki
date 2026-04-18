# Translations

FluxShops ships with English (`en_us`) and Czech (`cs_cz`) translations. All user-facing text - chat messages, GUI labels, hologram strings, tooltips - is driven by these files.

---

## Location

Translation files live in `plugins/FluxShops/translations/`. They are created automatically on first startup if they don't already exist. Editing these files and running `/fs reload` applies changes immediately without a restart.

---

## Switching Language

Use `/fs language <code>` (requires `fluxshops.language`), or set it in `config.yml`:

```yaml
language: en_us
```

The code must match the filename - `en_us` for `en_us.yml`, etc.

---

## Adding a Language

Copy `en_us.yml` to a new file (e.g. `de_de.yml`), translate the values, and either reload with `/fs language de_de` or set `language: de_de` in config. The key structure must be preserved exactly - only the values should change.

---

## Text Format

All strings support **MiniMessage** tags:

```
<red>Hello</red>
<bold>Bold text</bold>
<gradient:gold:yellow>FluxShops</gradient>
<hover:show_text:'<gray>Tooltip'>Hover me</hover>
```

Legacy `&` color codes and `&#RRGGBB` hex codes are also supported and can be mixed freely with MiniMessage in the same string:

```
&aGreen text with <bold>bold MiniMessage</bold>
```

Placeholders within strings use `{0}`, `{1}`, `{2}` etc. - the expected values are documented in comments above each key in the default `en_us.yml`.

---

## Hologram Strings

Hologram text uses legacy `§` color codes (not MiniMessage) because it is rendered by Minecraft's raw text display entity, which doesn't process Adventure components directly. The relevant keys are under `hologram-*` in the translation file.
