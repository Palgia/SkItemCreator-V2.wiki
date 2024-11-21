# Get started
If your item is a block you can customize its behaviors, drops, allowed tools and more!

# ⚠ Known issues
It's important to acknowledge some issues I can't resolve for now.
* Custom block can't be pushed by pistons.
* Please avoid using blocks that have certain physics (melt, leaves decay, gravity etc.) because these physics are not supported. Blocks will lost their NBT if they are changed by physics.
* Explosions are supported by custom-blocks **HOWEVER** for unknown reasons explosions from Skript (using create explosion effect) can cause issues sometimes.

# All options

## Self drop
Set to true if you want your block to drop itself when mined or exploded.
```yaml
  self-drop: true
```

## Clear natural drops
Set to true to remove all vanilla drops.
```yaml
  clear-natural-drops: true
```

## Immune to explosions
Set to true to make your block invincible against explosions.
```yaml
  immune-to-explosions: true
```

## Drops
Drops of your block. Can be vanilla items or items from SkItemCreator.
```yaml
  drops:
    - GUNPOWDER
    - my-custom-item
```

## Whitelisted tools
Tools that are allowed to break the block. Can be vanilla items or items from SkItemCreator.
```yaml
  whitelisted-tools:
    - DIAMOND_PICKAXE
    - custom-pickaxe
```

## Blacklisted tools
Tools that aren't allowed to break the block. Can be vanilla items or items from SkItemCreator.
```yaml
  blacklisted-tools:
    - DIAMOND_PICKAXE
    - custom-pickaxe
````

## Skript effects
Execute skript code depending on which events you define.
```yaml
  skript:
    1:
      #Events can be PLACE, BREAK, WALK
      event: BREAK
      execute:
      - create fake explosion at event-block
      - spawn 6 silverfish at event-block
```

Events can be BREAK, PLACE or WALK.

