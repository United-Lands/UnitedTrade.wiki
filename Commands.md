# Admin commands

All admin commands run with `/unitedtradeadmin`. This guide uses the shorter alias `/uta`.

## General commands

* `/upa reload` Reloads the config files and refreshes caches by reloading all trade points, dropoff points, templates and tracked orders from files.

## Trade Points

* `/uta tradepoints ...`
    * `create <name>` — Creates a new trade point at the current location and spawns a lectern (facing in the same direction as the player running the command). `<name>` is an internal name (i.e. will not be publicly visible) and should ideally be unique so that it can be easily distinguished from other trade points.
    * `remove` — Removes the **closest** trade point within a two block radius around the player.
    * `restock` — Instantly generates a new trade order book for this trade point, if there is currently no trade order book in the lectern.
    * `set ...` (will apply to the **closest** trade point within a two block radius around the player)
        * `info` — Displays the trade point's internal values.
        * `enabled <true|false>` — If enabled, the trade point will start generating new trade order books during update intervals. _Default: false_
        * `name <name>` — Sets a new internal name.
        * `ownerName <name>` — The flavour display name that will be used in trade order books as the contractor. **Caution:** Use underscores (_) as spaces. _Default: 'NPC_Trader'_
        * `pickupCooldown <number>` — Sets the cooldown (in **seconds**) per player for picking up trade order books from this trade point. _Default: 0_
        * `currentOrderNo <number>` — Sets the flavour order number that will be displayed as the name of the trade order book, formatted to eight digits (e.g. 'Order No. 00000001') and raised by 1 for each new order. _Default: 0_
        * `applyContractPenalties <true|false>` — If enabled, new orders will carry a contract penalty (defined by `contractPenalty`) that will be deducted from the player's account if the order is not fulfilled in time. _Default: false_
        * `contractPenalty <decimal_number>` — Sets the percentage of the trade order value that will be set as the penalty for not fulfilling the order in time. _Default: 0.1_
        * `requiredPermissions`  — Comma-separated list of permision nodes (e.g. "some.permission,some.other.permission"). The player needs to have **all** permissions to be able to take orders from this trade point.
        * `blacklistedPermissions`   — Comma-separated list of permision nodes (e.g. "some.permission,some.other.permission"). The player may not have **any** of the listed permissions to be able to take orders from this trade point.
    * `addtemplate <template_name>` — Adds an order template (as defined in the config files) that this trade point will use to generate new trade order books. Trade points will  not generate orders unless there is at least one template added.
    * `removetemplate <template_name>` — Removes an order template from the list of possible order templates this trade point will use for generating trade order books.

## Dropoff points

* `/uta dropoffpoints ...`
    * `create <trade_point_name>` — Creates a new dropoff point for the trade point with `<trade_point_name>` at the current location and spawns a trapped chest (facing in the same direction as the player running the command).
    * `remove` — Removes the **closest** dropoff point within a two block radius around the player.