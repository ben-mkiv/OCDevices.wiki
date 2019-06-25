# Database Adapter

allows to set entries in a Database Upgrade by item names

```lua
component.database_adapter.setItem(Integer:slot, String:itemName[, Integer:metaValue]):boolean
```

```lua
component.database_adapter.setItem(1, "minecraft:stained_glass", 5)
-- sets the 1st slot of the Database to "lime stained glass"
```