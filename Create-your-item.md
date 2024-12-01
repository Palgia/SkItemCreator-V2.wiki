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

You can use placeholders. See more [here](https://github.com/Palgia/SkItemCreator-V2/wiki/Placeholders).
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
For placeholders, see more [here](https://github.com/Palgia/SkItemCreator-V2/wiki/Placeholders).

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

# Stats
Add stats from SkRPG.

```yaml
stats:
  - "speed:10"
  - "lifesteal:4"
```

You can add ranged stats too.

```yaml
stats:
  - "speed:10~14"
```
Use the API or use /skic randomgen <id> to get an item with randomized stats amounts.

You can use **hide-stat-lore** to hide the stats in the lore. You can show them manually with the stat placeholder. See more here.
**NOTE: If your item can be random generated, set hide-stat-lore to true AND write the placeholders in the lore.**

```yaml
hide-stat-lore: true
`````

# Enchantments
Apply vanilla enchantments to your item.

```yaml
enchants:
  - "sharpness:4"
  - "efficiency:2"
```

# Permission
Configure a permission to use your item.

```yaml
permission: permission.test
```

# Attributes
Apply attributes in your item. See more [here](https://minecraft.wiki/w/Attribute).
You can add as many attributes as you want.

```yaml
attributes:
  1:
    name: "minecraft:attack_speed"
    operation: add_value
    amount: 10
    slot: any
    show-in-tooltip: true
  2:
    name: "minecraft:attack_damage"
    operation: add_value
    amount: 10
    slot: any
    show-in-tooltip: true  
```

# Custom NBT tags
Store your custom NBT tags.
You can add as many tags as you want  
**Available types**: STRING, FLOAT, BYTE, LONG, SHORT, INTEGER

```yaml
custom-nbt:
  1:
    name: my-tag
    type: STRING
    value: "hey"
  2:
    name: cool-tag
    type: INTEGER
    value: 8
```

# Skull skin
Apply a custom skin for your PLAYER_HEAD item.

```yaml
skull-skin: eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDJhZTVkNzI4ZjkyYjc5ZDM1MTBiN2E4NDA3MTBlOThmNTYyY2IxZWRlMmQwZTkwMjdiYTYwZDllN2QyMzMyNiJ9fX0=
```

# Trim
```yaml
trim:
  pattern: VEX
  material: DIAMOND
```

# Color
Dye your item with a decimal color. Pick decimal colors [here](https://minecraft.wiki/w/Data_component_format#dyed_color).
```yaml
color: 
  decimal: 3117179
  show-in-tooltip: false
```

# Glint
Add a glint effect, or remove it.
```yaml
glint: true
```

# Hide tooltip
```
hide-tooltip: true
```

# Hide additional tooltip
```yaml
hide-additional-tooltip: true
```

# Max stack size
```yaml
max-stack-size: 10
```

# Unbreakable
```yaml
unbreakable:
  value: true
  show-in-tooltip: false
```

# Repair cost
```yaml
repair-cost: 10
```

# Use cooldown
Apply a cooldown and define a group. By defining a group, its cooldown is shared with all items that has the same group.
```yaml
use-cooldown:
  seconds: 5
  group: "custom_group"
```

# Item model
The resource location of the item, which references model /assets/<namespace>/models/item/<id>.

```yaml
item-model: "my-pack:mythril-sword"
```

# Tooltip style
The resource location of the custom sprites for the tooltip background and frame which references textures /assets/<namespace>/textures/gui/sprites/tooltip/<id>_background and /assets/<namespace>/textures/gui/sprites/tooltip/<id>_frame.

``` yaml
tooltip-style: "my_tooltip"
```

# Max damage
Define max durability of your item.

```yaml
max-damage: 20
```

# Recipes
Only works with KNOWLEDGE_BOOK item. Define recipes that will be unlocked by right-clicking with your book.

```yaml
recipes:
  - "minecraft:diamond_sword"
  - "minecraft:redstone_lamp"
```

# Stored enchantments
Only works with ENCHANTED_BOOK item. Define stored enchantments.
You can add as many enchants as you want.  
```yaml
stored-enchantments:
  1:
    name: "minecraft:density"
    level: 2
  2:
    name: "minecraft:soul_speed"
    level: 1
```

# Food
Add a food behavior to your item. It will be consumable with a custom nutrition and saturation amount.

```yaml
food:
  nutrition: 5
  saturation: 3
  can-always-eat: true
```

# Tool
Add a tool behavior to your item.
You can add as many rules as you want.

```yaml
tool:
  max-stack-size: 1
  max-damage: 300
  damage: 0
  default-mining-speed: 2
  damage-per-block: 1
  rules:
    1:
      blocks:
        - "minecraft:dirt"
        - "minecraft:stone"
      correct-for-drops: true
      speed: 0.1
```

# Potion
Customize your potion.
You can add as many effects as you want.

```yaml
potion:
  id: "minecraft:weakness"
  custom-color: 7709596
  effects:
    1:
      id: "minecraft:jump_boost"
      amplifier: 1
      duration: 120
      ambient: false
      show_particles: true
      show_icon: false
```

# Equippable
Define an equippable slot for your item, with other options.  
**slot** must be defined. Everything else is optional.

```yaml
equippable:
  slot: head
  equip-sound: entity.zombie.hurt
  model: "minecraft:diamond_leggings"
  dispensable: true
  swappable: true
  damage-on-hurt: true
  camera-overlay: "minecraft:block/glass"
```

# Disable behaviors
Disable certain behaviors when using your item.

```yaml
disabled-behaviors:
  - DAMAGE
  - DROP_ON_DEATH
  - SHOOT
  - CONSUME
```

**All values**: DROP, DAMAGE, DROP_ON_DEATH, SHOOT, LEFT_CLICK, RIGHT_CLICK, PICKUP, MOB_PICKUP, CONSUME  
_(DROP_ON_DEATH will keep your item in your inventory after death.)_

# Advanced enchantments
Apply enchants from Advanced Enchantments.

```yaml
advanced-enchants:
  - "archer:2"
  - "bleed:1"
```

# Skript effects
Add skript code that will be triggered depending on which event your define.

```yaml
skript:
  1:
    #In ticks
    cooldown: 10
    #Events can be RIGHT_CLICK, LEFT_CLICK, CONSUME, SHOOT, ATTACK
    event: LEFT_CLICK
    #Code to execute
    execute:
      - broadcast "&bHello!"
      - wait 2 seconds
      - myfunction()
```

**All events**: RIGHT_CLICK, LEFT_CLICK, CONSUME, SHOOT, ATTACK _(more soon)_

# MythicMobs skills
Execute skills from mythicmobs.

```yaml
mythic-skills:
  1:
    #Events can be RIGHT_CLICK, LEFT_CLICK, CONSUME, SHOOT, ATTACK
    event: LEFT_CLICK
    skill: my-cool-skill
```

**All events**: RIGHT_CLICK, LEFT_CLICK, CONSUME, SHOOT, ATTACK _(more soon)_

# Custom damage
Allows you to set a fixed damage amount or a range between two values.

```yaml
custom-damage: 20
```

```yaml
custom-damage: 30~60
```

You can display your custom damage in a lore with its placeholder. See more [here](https://github.com/Palgia/SkItemCreator-V2/wiki/Placeholders).
You can change how custom damage is displayed in **config.yml**.

# Spawner
If your item is a SPAWNER, you can change its content.

```yaml
spawner:
  entity: spider
  id: "my-spawner"
  delay: 2
  max-nearby-entities: 10
  required-player-range: 16
  spawn-count: 1
  max-spawn-delay: 10
  min-spawn-delay: 5
```

# Damage resistant
See all damage tags here: https://minecraft.wiki/w/Tag#Damage_type_tags
```yaml
damage-resistant: "#is_fire"
```
This example will make your item immune to fire, like netherite armor.

# Consumable
```yaml
consumable:
  consumable-seconds: 2.5
  #[OPTIONAL] Default to 'eat'
  animation: brush
  #[OPTIONAL] Default to 'entity.generic.eat'
  sound: entity.pig.hurt
  #[OPTIONAL] Default to true
  has-particles: false
```

# Can break
Only works with adventure gamemode.
```yaml
can-break:
  blocks:
  - "oak_log"
```

# Block state
```yaml
block-state:
  type: facing
  value: north
```

# Glider
```yaml
glider: true
```
Setting glider to true will give your item the same physics from elytras.

# Custom block
If your item is a block you can customize its behaviors. See more [here](https://github.com/Palgia/SkItemCreator-V2/wiki/Custom-blocks#-known-issues).
```yaml
custom-block:
  self-drop: true
  clear-natural-drops: true
  immune-to-explosions: true
  drops:
    - GUNPOWDER
  whitelisted-tools:
    - DIAMOND_PICKAXE
    - custom-pickaxe
  blacklisted-tools:
    - IRON_PICKAXE
  skript:
    1:
      event: BREAK
      execute:
      - create fake explosion at event-block
      - spawn 6 silverfish at event-block
```