# Get started

It's pretty simple.

Create a .yml file in plugins/SkItemCreator/items (example: myitem.yml)
Set the options you want to use in your .yml file and do /skic reload [filename] (example: /skic reload myitem)
Done!

An item **all-options-here.yml** is added by default with ALL possible options available. Useful for copy/pasting!

# Item type

Define the type and the value of your item.

Available types:
| Types   | Description                       |
|-----------|-----------------------------|
| VANILLA | An item from Minecraft |
| ITEMSADDER | An item ID from ItemsAdder |
| ORAXEN | An item ID from Oraxen |
| MYTHICMOBS or CRUCIBLE | An item ID from MythicMobs |
| VARIABLE | A variable from Skript |

Examples:
``` yaml
item:
  type: VANILLA
  value: IRON_INGOT
```
``` yaml
item:
  type: VARIABLE
  value: my-skript-variable.test
```
``` yaml
item:
  type: ORAXEN
  value: blood_sword
```

# Custom name
```yaml
name: "&aMy item"
```
This value supports hex colors.
```yaml
name: "<#f60e57>My item"
```

You can use placeholders. See more here.
```yaml
name: "{placeholder:papi:oraxen_heart} &cLove sword"
```

# Lore
```yaml
lore:
  - "&fLine 1"
  - "<#f60e57>Hex line"
  - "{placeholder:rarity:legendary}"
```
For placeholders, see more here.

# Item category
Useful for sorting your items. You can search for specific categories with /skic gui category <category>.
You can use the API too to get the category of an item.

```yaml
item-category: swords
```

# Rarity
Create your own rarities in config.yml and apply it with this:
```yaml
rarity: legendary
```

**NOTE: This won't add a line in your lore! Use the rarity placeholder for that. See more here.**