File: prices.yml

Defines the prices of materials that the order generator will use for new trade orders. 

```
global-adjustment: 3.0 # a factor to adjust all prices with
materials:

  # ---------
  #   WOOD
  #----------

  # LOGS & STEMS (Natural Blocks)
  OAK_LOG: 1.0
  BIRCH_LOG: 1.0
  SPRUCE_LOG: 1.1
  DARK_OAK_LOG: 1.1
  JUNGLE_LOG: 1.2
  ACACIA_LOG: 1.1
  MANGROVE_LOG: 1.2
  ...
```

The config can use either vanilla Bukkit material names, or custom item names that are supported by the UnitedLib helper library. For the latter, define the namespaced key and the price, e.g.:

```
  'mynamespace:my_custom_item': 100
```

The setting `global-adjustment` can be used to globally raise all listed prices by the given factor.