# Get started

SkItemCreator V2 features a brand new placeholder system for your item's lores and names!

```yaml
{placeholder:<type>:<value>}
```

# All types

| Type   | Description | Example |
|-----------|-----------|-----------|
| rarity | Shows your item's rarity. See more [here](https://github.com/Palgia/SkItemCreator-V2/wiki/Create-your-item#rarity). | ``` {placeholder:rarity:legendary} ``` |
| stat | Shows a stat. Needs to be applied in stats option. See more [here](https://github.com/Palgia/SkItemCreator-V2/wiki/Create-your-item#rarity). | ``` {placeholder:stat:speed} ``` |
| var | Returns a skript variable. | ``` {placeholder:var:my-skript-variable} ``` |
| papi | Returns a global PlaceholderAPI placeholder. | ``` {placeholder:papi:oraxen_heart} ``` |
| condition | Returns the lore display of a condition. See more [here](https://github.com/Palgia/SkItemCreator-V2/wiki/Conditions). | ``` {placeholder:condition:my-condition} ``` |
| custom-damage | Returns the lore display of your custom damage. See more [here](https://github.com/Palgia/SkItemCreator-V2/wiki/Conditions). | ``` {placeholder:custom-damage} ``` |

# Examples

```yaml
item:
  type: VANILLA
  value: IRON_SWORD

name: "&3Critical Dagger"

lore:
  - "&fA dagger made of an"
  - "&fenchanted steel."
  - ""
  - "{placeholder:stat:crit_chance}"
  - ""
  - "{placeholder:rarity:common}"

stats:
  - "crit_chance:8"

