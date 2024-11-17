# Default file
You can create your own armor sets in **armor-sets.yml.**

Default file can be found below, with an example for the leprechaun armor set.

```yaml
armor-sets:
  leprechaun:
    items:
      helmet: leprechaun-helmet
      chestplate: leprechaun-chestplate
      leggings: leprechaun-leggings
      boots: leprechaun-boots
    equip-message: "&a&lLeprechaun armor &eis now active!"
    equip-sound:
      value: entity.villager.trade
      pitch: 2
      volume: 1
    skript:
      on-equip:
        - "apply infinite speed to player"
      on-unequip:
        - "remove speed from player"      
```

# Events

You can code your armor set with your own skripts by using events from SkItemCreatorV2.

## On armor set equip
```yaml
[skitemcreator[ ]]armor[ ]set equip:
```

Example:

```yaml
on armor set equip:
    broadcast "%event-player% has equipped the armor set %event-string%
```

## On armor set unequip
```yaml
[skitemcreator[ ]]armor[ ]set unequip:
```

Example:
```yaml
on armor set unequip:
    broadcast "%event-player% has unequipped the armor set %event-string%
```

# Expressions

## Current armor set
Returns the current equipped armor set of a player
```yaml
[skitemcreator[ ]]armor set of %player%
```

Example:
```yaml
on damage of player:
    if armor set of attacker is "berserker":
        add 2 to damage
```