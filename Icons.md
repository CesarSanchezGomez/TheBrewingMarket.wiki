All GUI icons support Minecraft data components for full customization. Every icon requires a `material` field and can use any combination of the components described below.

```yaml
close-icon:
  symbol: 'C'
  material: 'PLAYER_HEAD'
  profile:
    textures: 'eyJ0ZXh0dXJlcyI6ey...'
  custom_name: '<gradient:#C173FF:#950DFF><b>Close</b></gradient>'
  enchantment_glint_override: true
  tooltip_display:
    hidden_components:
      - 'enchantments'
```

---

## `material`

**Required.** Any valid Minecraft material name in uppercase.

```yaml
material: 'DIAMOND'
```

---

## `custom_name`

The item's display name. Supports [[MiniMessage](https://docs.advntr.dev/minimessage/format.html)](https://docs.advntr.dev/minimessage/format.html) formatting.

```yaml
custom_name: '<gradient:#C173FF:#950DFF><b>Sell drink</b></gradient>'
```

---

## `lore`

A list of lines shown below the item name. Each line supports MiniMessage formatting. Use `''` for blank lines.

```yaml
lore:
  - ''
  - ' <white>Price: <#C173FF>{money}</#C173FF></white> '
  - ''
```

---

## `profile`

Sets a player head texture. Automatically switches the material to `PLAYER_HEAD`.

**By player name:**
```yaml
profile: 'Steve'
```

**By base64 texture** (recommended for consistency):
```yaml
profile:
  textures: 'eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L...'
```

Texture values can be obtained from sites like [[minecraft-heads.com](https://minecraft-heads.com/)](https://minecraft-heads.com).

---

## `enchantments`

A map of enchantment registry names to their levels.

```yaml
enchantments:
  sharpness: 5
  unbreaking: 3
```

---

## `custom_model_data`

Custom model data with four optional sub-fields.

```yaml
custom_model_data:
  floats: [1.0, 2.5]
  flags: [true, false]
  strings: ['variant_a']
  colors: [16711680]
```

---

## `item_model`

Sets a custom item model using a namespaced key (resource pack required).

```yaml
item_model: 'myplugin:custom_sword'
```

---

## `potion_contents`

Customizes the potion bottle color. Only valid for `POTION`, `SPLASH_POTION`, `LINGERING_POTION`, or `TIPPED_ARROW`.

```yaml
material: 'POTION'
potion_contents:
  custom_color: 9768447
```

The color is an RGB integer. To convert: `#950DFF` = `9768447`.

---

## `tooltip_display`

Controls tooltip visibility.

- `hide_tooltip: true` hides the entire tooltip on hover.
- `hidden_components` hides specific data components from the tooltip.

```yaml
tooltip_display:
  hide_tooltip: false
  hidden_components:
    - 'potion_contents'
    - 'enchantments'
```

---

## `tooltip_style`

Sets a custom tooltip background style using a namespaced key (resource pack required).

```yaml
tooltip_style: 'myplugin:dark_tooltip'
```

---

## `enchantment_glint_override`

Forces the enchantment glint on or off regardless of actual enchantments.

```yaml
enchantment_glint_override: true
```