Both the sell button (`sell-icons`) and the sell-all button (`sell-all-icons`) support two display states and an `action` block.
 
## States
 
| Key | When shown |
|---|---|
| `allow-icon` | There are brews available to sell |
| `deny-icon` | No brews are available to sell |
 
Both states accept all standard [[Icons]] components (`material`, `custom_name`, `lore`, etc.).
 
```yaml
sell-icons:
  symbol: 'B'
  allow-icon:
    material: 'POTION'
    potion_contents:
      custom_color: 9768447
    tooltip_display:
      hidden_components:
        - 'potion_contents'
    custom_name: '<gradient:#C173FF:#950DFF>● <b>Sell drink</b></gradient>'
    lore:
      - ' <white>Sell all brews for <#C173FF>{money}</#C173FF> coins.</white> '
    action:
      sound:
        type: 'sound'
        value: 'minecraft:block.amethyst_block.place'
      message:
        type: 'message'
        value: '<green>You sold <gold>{sold_amount}</gold> brews for <gold>{money}</gold>!</green>'
  deny-icon:
    material: 'GLASS_BOTTLE'
    custom_name: '<gradient:#FF7373:#FF0D0D><b>Nothing to sell!</b></gradient>'
```
 
## Actions
 
Actions are defined inside `allow-icon.action` and run when the player clicks the button. Each action is a named key with a `type` and a `value`.
 
| Type | Description |
|---|---|
| `sound` | Plays a sound to the player. `value` is a Minecraft sound key. |
| `message` | Sends a chat message to the player. `value` supports MiniMessage and placeholders. |
 
```yaml
action:
  sound:
    type: 'sound'
    value: 'minecraft:block.amethyst_block.place'
  message:
    type: 'message'
    value: '<green>Sold <gold>{sold_amount}</gold> brews for <gold>{money}</gold>!</green>'
```
 
## Placeholders
 
Available in `lore` and `action.message` values:
 
| Placeholder | Description |
|---|---|
| `{money}` | Formatted total currency amount from the sale |
| `{sold_amount}` | Number of brews sold |
 
## Difference Between Sell and Sell All
 
- `sell-icons` — sells only the brews placed in the GUI item slots.
- `sell-all-icons` — sells brews in the GUI slots **and** any brews in the player's inventory.