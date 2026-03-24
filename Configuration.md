# Configuration

## Language

```yaml
lang: 'en_US'
```

## Prices

```yaml
prices:
  default: 10
  beer: 0.1
  wine: 150
  whiskey: 200
```

Final price:

```
final_price = base_price * brewery:score
```

## Layout

```yaml
layout:
  - "JKMLTLMKJ"
  - "IIIIIIIII"
```

Symbols define GUI behavior and are mapped in config.
