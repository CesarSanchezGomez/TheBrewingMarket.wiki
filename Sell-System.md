Sell buttons use two states:

## allow-icon
Shown when items exist.

## deny-icon
Shown when empty.

### Example

```yaml
action:
  sound:
    type: 'sound'
    value: 'minecraft:block.amethyst_block.place'
  message:
    type: 'message'
    value: 'Sold!'
```

## Placeholders

- {money}
- {sold_amount}