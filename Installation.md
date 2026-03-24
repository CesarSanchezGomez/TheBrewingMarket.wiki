BrewMarket supports custom language files stored in `plugins/BrewMarket/lang/`.
 
## Selecting a Language
 
Set the `lang` key in `config.yml` to the filename (without extension) of the language file to load:
 
```yaml
lang: 'en_US'
```
 
### Built-in Languages
 
| Value | Language |
|---|---|
| `en_US` | English (United States) |
| `es_MX` | Spanish (Mexico) |
| `es_ES` | Spanish (Spain) |
 
## Creating a Custom Translation
 
1. Copy an existing file from `plugins/BrewMarket/lang/` — for example, `en_US.yml` — and rename it to your locale (e.g., `fr_FR.yml`).
2. Translate the values. Do not change the keys.
3. Set `lang: 'fr_FR'` in `config.yml`.
4. Run `/brewmarket reload`.
 
## Formatting
 
All message values support [MiniMessage](https://docs.advntr.dev/minimessage/format.html) formatting.
 
## Placeholders
 
| Placeholder | Description |
|---|---|
| `{prefix}` | Plugin prefix defined at the top of the lang file |
| `{money}` | Formatted currency amount |
| `{sold_amount}` | Number of brews sold |