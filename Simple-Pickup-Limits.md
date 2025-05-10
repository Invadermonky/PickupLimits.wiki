# Simple Pickup Limits

Simple Pickup Limit methods are for creating basic limit groups. They can be defined using IIngredient values. Simple limits cannot be modified after being defined.

> [!NOTE]
> Simple Pickup Limits scan a player's inventory, armor, baubles, and offhand. Any item found that exceeds the pickup limit will be removed from the player's inventory and dropped onto the ground.

<br>

---

## Importing the Package
It might be required for you to import the package if you encounter any issues.

### Crafttweaker/GroovyScript
```groovy
import mods.pickuplimits.PickupLimit;
```
<br>

---

## Simple Limits

|   Parameter    |    Type    | Description                                                                                                                                                                                                                    |
|:--------------:|:----------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  `groupName`   |  Required  | The name of this pickup group. This value must be unique for all defined limit groups. Duplicates will overwrite previous entries.                                                                                             |
| `defaultLimit` |  Required  | The maximum limit for this group. Any items found that exceed this limit will be removed from the player's inventory and dropped onto the ground.                                                                              |
| `limitMessage` | *Optional* | A message that will display when items cannot be picked up or are dropped. This can be a string value or a translation key. Including a `%s` in the value will cause the ItemStack display name to be included in the message. |
|    `items`     |  Required  | Any ingredient that you want added to this group. Additional entries can be added by separating them with a comma.                                                                                                             |

### Crafttweaker
```zenscript
//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, IIngredient... items);
mods.pickuplimits.PickupLimit.simplePickupLimit("stone", 32, <minecraft:stone:*>, <ore:cobblestone>);

//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage, IIngredient... items);
mods.pickuplimits.PickupLimit.simplePickupLimit("stone", 32, "your.translation.key", <minecraft:stone:*>, <ore:cobblestone>);   //Set translation key in a lang file
mods.pickuplimits.PickupLimit.simplePickupLimit("stone", 32, "You cannot carry any more stone", <minecraft:stone:*>, <ore:cobblestone>);
```

### GroovyScript
```groovy
//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, IIngredient... items)
mods.pickuplimits.PickupLimit.simplePickupLimit('stone', 32, item('minecraft:stone:*'), ore('cobblestone'))

//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage, IIngredient... items)
mods.pickuplimits.PickupLimit.simplePickupLimit('stone', 32, 'your.translation.key', item('minecraft:stone:*'), ore('cobblestone'))    //Set translation key in a lang file
mods.pickuplimits.PickupLimit.simplePickupLimit('stone', 32, 'You cannot carry any more stone', item('minecraft:stone:*'), ore('cobblestone'))
```
