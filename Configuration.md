
# Configuration

The main configuration file is located at:

`plugins/BrewMarket/config.yml`

---

## Language

```yaml
lang: 'en_US'
```

The language file is taken from `plugins/BrewMarket/lang/`.

**Available languages:**

- `en_US`
- `es_MX`
- `es_ES`

You can create your own by copying an existing file.

## Prices

```yaml
prices:
  default: 10
  beer: 0.1
  wine: 150
  whiskey: 200
```

## Formula

```yaml
final_price = base_price * brewery:score
```

- `brewery:score` ranges from **0.01** to **1.0**
- If not defined → `default` price is used
- If set to **0** → the item cannot be sold

## Layout

```yaml
layout:
  - "JKMLTLMKJ"
  - "IIIIIIIII"
  - "IIIIIIIII"
  - "IIIIIIIII"
  - "IIIIIIIII"
  - "JKMBCSMKJ"
```

Each character represents a slot type.

## Slot Mapping

| Config Key                  | Description                  |
|-----------------------------|------------------------------|
| `item-slot.symbol`          | Player input slots           |
| `sell-icons.symbol`         | Sell button                  |
| `sell-all-icons.symbol`     | Sell all button              |
| `close-icon.symbol`         | Close GUI                    |
| `title-icon.symbol`         | Title                        |
| `decorative-icons.*.symbol` | Decorative slots             |
