# Get started

Conditions have greatly evolved since SkItemCreator V1, allowing infinite customization.      
Create conditions to use your items easily, step by step.

## Create your condition

In **config.yml** you can register your own conditions. 2 conditions are present by default, as example.  

```yaml
conditions:
  <condition name>:
    lore-display: "<display in lore>"
    check:
      placeholder-type: <type of placeholder>
      placeholder: <value>
```

### Placeholder types

There is 3 placeholder types.  

| Types   | Description                       |
|-----------|-----------------------------|
| PAPI-GLOBAL | A global placeholder from PlaceholderAPI |
| PAPI-PLAYER | A player placeholder from PlaceholderAPI |
| VARIABLE | A Skript variable |

After choosing your placeholder type, just write its name in ```placeholder:```
For **Skript variables**, write it without { and }.
For **placeholders from PlaceholderAPI**, write it without %.

#### Examples
```yaml
conditions:
  player-food:
    lore-display: "&4◆ &aFood level &crequired: &f{value}"
    check:
      placeholder-type: PAPI-PLAYER
      placeholder: "player_food_level"
```

```yaml
conditions:
  custom-money:
    lore-display: "&4◆ &aCustom money &crequired: &f{value}"
    check:
      placeholder-type: VARIABLE
      placeholder: "custom-money::{uuid}"
```

For variables, you can use **{uuid}** as a placeholder for the player's uuid and **{player}** for the player's name.

## Use your condition

After creating your condition, you can use it in every item configuration.

```
conditions:
  <condition name>:
    message: <message to send when the condition is not met>
    comparator: <type of comparator>
    value: <value>
```

### Comparators
Use a comparator to compare your condition to a value.  

| Comparators   | Description                       |
|-----------|-----------------------------|
| = | Equals |
| >= | Greater than or equal to |
| > | Greater than |
| <= | Smaller than or equal to |
| < | Smaller than |