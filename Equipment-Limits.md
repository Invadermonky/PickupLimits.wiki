# Equipment Limits #
The Equipment Limit is a a specialized type of Pickup Limit. Where Pickup Limits scan a player's inventory for items and calculate a total based on count, Equipment Limits focus on currently equipped items. The focus on equipped items comes with two major differences from Pickup Limits.

First, any item found that exceeds the equipment group limit will be unequipped and placed in the player's inventory instead of being dropped on the ground. The only exception to this are items held in the player's mainhand (see [Equipment Inventory Expansion](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limit-Builder#equipment-inventory-expansion)).

Second, in the place of ore dictionary entries, equipment limit groups allow you to specify limits based on enchantments. This means that limit values per item are calculated slightly different than normal pickup limits (see [Limit Calculation](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limit-Builder#limit-calculation)).

