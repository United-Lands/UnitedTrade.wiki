# Materials Config

File: materials.yml

Defines the groups and prices of materials that the order generator will use for new trade orders. The depth of the definition tree is arbitrary, but the node used in order templates **must** contain the two sections _price_ and _materials_.

Example:

```
wood:
  rare:
    raw:
      normal:
        price: 10
        materials:
          - MANGROVE_WOOD
          - PALE_OAK_WOOD
          - MANGROVE_LOG
          - PALE_OAK_LOG
      stripped: 
        price: 12
        materials:
          - STRIPPED_MANGROVE_WOOD
          - STRIPPED_PALE_OAK_WOOD
          - STRIPPED_MANGROVE_LOG
          - STRIPPED_PALE_OAK_LOG
    planks:
      price: 10
      materials:
        - MANGROVE_PLANKS
        - PALE_OAK_PLANKS
    fences:
      price: 16
      materials:
        - MANGROVE_FENCE
        - MANGROVE_FENCE_GATE
        - PALE_OAK_FENCE
        - PALE_OAK_FENCE_GATE
  general:
    price: 5
    materials:
    - OAK_LOG
    - SPRUCE_LOG
    - BIRCH_LOG

```

For this example definition, an order template could use "wood.rare.raw.normal", "wood.rare.raw.stripped", "wood.rare.planks", "wood.rare.fences" and "wood.general" as random groups to pick materials from.

`price` is used to determine the payout for the randomly generated order by multiplying the number of required items with their respective prices. With the example file above, an order requiring the player to gather 96 mangrove logs, 16 pale oak fences and 64 oak logs will have a payout of 96*10 + 16*16 + 64*5 = 1,536.