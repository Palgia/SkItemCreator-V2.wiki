# Get Started
You can create your own kits with your items from SkItemCreator!

## Options

### Cooldown
Define a cooldown for your kit, in seconds.
```yaml
cooldown: 120
```
This cooldown is equal to 120 seconds (2 minutes).

### Permission
Define a permission for your kit.
```yaml
permission: kit.permission
```

### Message
This is sent when a player gets a kit.
```yaml
message: "&eKit obtained successfully!
```

### Sound
Sound played when the kit is given to a player.
```yaml
    sound:
      value: entity.player.levelup
      volume: 1
      pitch: 1.5
```

### Deny message
Message sent when a player tries to get a kit without permission.

```
deny-message: "&cYou can't get this kit!"
```

### Cooldown message
Message sent when a kit is on cooldown. Use placeholder **{cooldown}** to shot the current cooldown.
``` yaml
    cooldown-message: "&cYou must wait &e{cooldown} &cbefore obtaining this kit again."
```

### Items
Items in the kit. You can use default vanilla items or items from SkItemCreator.
```yaml
    items:
      - 32 IRON_INGOT
      - 1 demon-sword
```

### Skript
Skript code executed when the kit is given to a player
```yaml
    skript:
      - broadcast "%player% is the best!"
```


## Example 
```yaml
kits:
  example:
    #[Optional] Cooldown in seconds.
    cooldown: 120

    #[Optional] Permission
    permission: skic.kit.example

    #[Optional] Message sent when the kit is given
    message: "&aExample kit &eobtained!"

    #[Optional] Sound played when the kit is given
    sound:
      value: entity.player.levelup
      volume: 1
      pitch: 1.5

    #[Optional] Deny message sent when player doesn't have permission
    deny-message: "&cYou can't get this kit!"

    #[Optional] Cooldown message
    cooldown-message: "&cYou must wait &e{cooldown} &cbefore obtaining this kit again."

    #Items inside the kit. Can be vanilla or from SkItemCreator.
    items:
      - 32 IRON_INGOT
      - 1 demon-sword

    #{Optional] Skript code to execute when the kit is given
    skript:
      - broadcast "%player% is the best!"
```
