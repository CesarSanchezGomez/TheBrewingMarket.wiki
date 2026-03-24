The GUI layout is defined as a grid of single characters under the `layout` key in `config.yml`. Each row is a string of exactly 9 characters, and the number of rows determines the inventory size (up to 6 rows).
 
```yaml
layout:
  - "JKMLTLMKJ"
  - "IIIIIIIII"
  - "IIIIIIIII"
  - "IIIIIIIII"
  - "IIIIIIIII"
  - "JKMBCSMKJ"
```
 
Each character is a **symbol** that maps to a slot type configured elsewhere in `config.yml`.
 
## Slot Types
 
| Symbol (example) | Config Key | Description |
|---|---|---|
| `I` | `item-slot` | Slots where players place brews to sell |
| `B` | `sell-icons` | Sell button — sells brews currently in the GUI |
| `S` | `sell-all-icons` | Sell All button — sells GUI brews + player inventory |
| `C` | `close-icon` | Closes the GUI |
| `T` | `title-icon` | Decorative title icon |
| `J`, `K`, `M`, `L` | `decorative-icons.*` | Decorative filler icons |
 
The actual characters are not fixed — they are defined by the `symbol` field inside each slot's config block. The layout grid just references whatever symbols you assign.
 
## Example: Changing the Layout
 
To add a second sell button, assign the same symbol to multiple positions:
 
```yaml
layout:
  - "IIIIIIIII"
  - "JKMBBBMKJ"
 
sell-icons:
  symbol: 'B'
  # ...
```
 
All three `B` positions will render as sell buttons.
 