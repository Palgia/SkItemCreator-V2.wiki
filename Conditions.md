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
