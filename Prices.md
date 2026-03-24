Brew sell prices are configured under the `prices` key in `config.yml`.

```yaml
prices:
  default: 10
  beer: 0.1
  wine: 150
  whiskey: 200
```

The key for each entry must match the recipe name as defined in TheBrewingProject. If a recipe is not listed, the `default` price is used.

## Price Formula

```
final_price = base_price * brewery:score
```

`brewery:score` is a value between `0.01` and `1.0` assigned by TheBrewingProject based on brew quality. A perfect brew yields the full base price; a poor-quality brew yields a fraction of it.

## Making a Brew Unsellable

Set its price to `0`:

```yaml
prices:
  bad_batch: 0
```

Players will not be able to sell that brew through the GUI.