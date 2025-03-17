# Simple Pickup Limits #

Simple Pickup Limit methods are for creating basic limit groups. They can be defined using ItemStacks or OreDictionary values. Simple limits cannot be modified after being defined.

> [!NOTE]
> Simple Pickup Limits will scan a player's inventory, armor, baubles, and offhand. Any item found that exceeds the pickup limit will be removed from the player's inventory and dropped onto the ground.

<br>

---

## Importing the Package ##
It might be required for you to import the package if you encounter any issues.

### Crafttweaker/GroovyScript ###
```groovy
import mods.pickuplimits.PickupLimit;
```

<br>

---

## Simple [IItemStack](https://docs.blamejared.com/1.12/en/Vanilla/Items/IItemStack/)/[ItemStack](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#itemstack) Limits ##

|   Parameter    |    Type    | Description                                                                                                                                                                                                                |
|:--------------:|:----------:|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  `groupName`   |  Required  | The name of this pickup group. This value must be unique for all defined limit groups. Duplicates will overwrite previous entries.                                                                                         |
| `defaultLimit` |  Required  | The maximum limit for this group. Any items found that exceed this limit will be dropped.                                                                                                                                  |
| `limitMessage` | *Optional* | A message that will display when items fail to pick up or are dropped. This can be a plain string or a translation key. Including a `%s` in the value will cause the ItemStack display name to be included in the message. |
|    `stacks`    |  Required  | Any stacks that you want added to this group. Additional ItemStacks can be added by separating them with a comma.                                                                                                          |

### Crafttweaker ###
```zenscript
//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, IItemStack... stacks);
mods.pickuplimits.PickupLimit.simplePickupLimit("stone", 32, <minecraft:stone>, <minecraft:cobblestone>);

//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage, IItemStack... stacks);
mods.pickuplimits.PickupLimit.simplePickupLimit("stone", 32, "your.translation.key", <minecraft:stone>, <minecraft:cobblestone>);   //Set translation key in a lang file
mods.pickuplimits.PickupLimit.simplePickupLimit("stone", 32, "You cannot carry any more stone", <minecraft:stone>, <minecraft:cobblestone>);
```

### GroovyScript ###
```groovy
//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, ItemStack... stacks)
mods.pickuplimits.PickupLimit.simplePickupLimit('stone', 32, item('minecraft:stone'), item('minecraft:cobblestone'))

//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage, ItemStack... stacks)
mods.pickuplimits.PickupLimit.simplePickupLimit('stone', 32, 'your.translation.key', item('minecraft:stone'), item('minecraft:cobblestone'))    //Set translation key in a lang file
mods.pickuplimits.PickupLimit.simplePickupLimit('stone', 32, 'You cannot carry any more stone', item('minecraft:stone'), item('minecraft:cobblestone'))
```
<br>

---

## Simple [IOreDictEntry](https://docs.blamejared.com/1.12/en/Vanilla/OreDict/IOreDictEntry/)/[OreDictIngredient](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#ore) Limits ##

|   Parameter    |    Type    | Description |
|:--------------:|:----------:|-------------|
|  `groupName`   |  Required  | The name of this pickup group. This value must be unique for all defined limit groups. Duplicates will overwrite previous entries. |
| `defaultLimit` |  Required  | The maximum limit for this group. Any items found that exceed this limit will be dropped. |
| `limitMessage` | *Optional* | A message that will display when items fail to pick up or are dropped. This can be a plain string or a translation key. Including a `%s` in the value will cause the ItemStack display name to be included in the message. |
| `oreDictEntries` |  Required  | Any ore dictionary entries that you want added to this group. Additional ore dictionary entries can be added by separating them with a comma. |

### Crafttweaker ###
```zenscript
//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, IOreDictEntry... oreDictEntries);
mods.pickuplimits.PickupLimit.simplePickupLimit("precious_gems", 64, <ore:gemDiamond>, <ore:gemEmerald>);

//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage, IOreDictEntry... oreDictEntries);
mods.pickuplimits.PickupLimit.simplePickupLimit("precious_gems", 64, "your.tranlsation.key", <ore:gemDiamond>, <ore:gemEmerald>);   //Set translation key in a lang file
mods.pickuplimits.PickupLimit.simplePickupLimit("precious_gems", 64, "You cannot carry any more gems", <ore:gemDiamond>, <ore:gemEmerald>);
```

### Groovyscript ###
```groovy
//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, OreDictIngredient... oreDictEntries)
mods.pickuplimits.PickupLimit.simplePickupLimit('precious_gems', 64, ore('gemDiamond'), ore('gemEmerald'))

//mods.pickuplimits.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage OreDictIngredient... oreDictEntries)
mods.pickuplimits.PickupLimit.simplePickupLimit('precious_gems', 64, 'your.translation.key', ore('gemDiamond'), ore('gemEmerald'))  //Set translation key in a lang file
mods.pickuplimits.PickupLimit.simplePickupLimit('precious_gems', 64, 'You cannot carry any more gems', ore('gemDiamond'), ore('gemEmerald'))
```
