# Pickup Limits #
Pickup Limits are limit groups that restrict the number of items a player is allowed to carry. PickupLimits scan the player's inventory and calculate a total based on number of items that match each limit group. Should the player exceed the maximum allowable limit, excess items will be dropped into the world.

Pickup Limit groups can be created that contain identical items, allowing for the creation of complex limit behavior.

For example, you can define one limit group as restricting the number of potions a player can carry to 8 total, and define a second group that restricts the player to only carrying 2 Healing Potions. This results in a situation where the player can carry 8 potions, but only 2 of these 8 can be Healing Potions.

This code required for this interaction can be seen in the example [here](https://github.com/Invadermonky/PickupLimits/wiki/Pickup-Limit-Builder#example-usage).