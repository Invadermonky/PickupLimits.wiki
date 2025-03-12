# Simple Pickup Limits #

Simple Pickup Limit methods are for creating basic limit groups. They can be defined using ItemStacks or OreDictionary values. Simple limits cannot be modified after being defined.
<br><br>

|   Parameter    |    Type    | Description                                                                                                                                                                                                                   |
|:--------------:|:----------:|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  `groupName`   |  Required  | The name of this pickup group. This value must be unique for all defined limit groups. Duplicates will overwrite previous entries.                                                                                            |
| `defaultLimit` |  Required  | The maximum limit for this group. Any items found that exceed this limit will be dropped.                                                                                                                                     |
| `limitMessage` | *Optional* | A message that will display when items fail to pick up or are dropped. This can be a plain string or a translation key. Including a `%s` in the value will cause the ItemStack display name to be displayed at that location. |
|    `stacks` / `oreDictEntries`   |  Required  | Any stacks or ore dictionary entries that you want added to this group. Additional ItemStacks or ore dictionary entries can be added by separating them with a comma.                                                                                                             |

<br>

---

## Crafttweaker ##
### Simple [IItemStack](https://docs.blamejared.com/1.12/en/Vanilla/Items/IItemStack/) Limits ###
```zenscript
//mods.pickuplimit.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, IItemStack... stacks);
mods.pickuplimit.PickupLimit.simplePickupLimit("stone", 8, <minecraft:stone>, <minecraft:cobblestone>);

//mods.pickuplimit.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage, IItemStack... stacks);
mods.pickuplimit.PickupLimit.simplePickupLimit("stone", 8, "You cannot carry any more stone", <minecraft:stone>, <minecraft:cobblestone>);
```

### Simple [IOreDictEntry](https://docs.blamejared.com/1.12/en/Vanilla/OreDict/IOreDictEntry/) Limits ###
```zenscript
//mods.pickuplimit.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, IOreDictEntry... oreDictEntries);
mods.pickuplimit.PickupLimit.simplePickupLimit("precious_gems", 64, <ore:oreDiamond>, <ore:oreEmerald>);

//mods.pickuplimit.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage, IOreDictEntry... oreDictEntries);
mods.pickuplimit.PickupLimit.simplePickupLimit("precious_gems", 64, "You cannot carry any more gems", <ore:gemDiamond>, <ore:gemEmerald>);
```
<br>

---

## Groovyscript ##
### Simple [ItemStack](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#itemstack) Limits ###
```groovy
//mods.pickuplimit.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, ItemStack... stacks);
mods.pickuplimit.PickupLimit.simplePickupLimit('stone', 8, item('minecraft:stone'), item('minecraft:cobblestone'));

//mods.pickuplimit.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage, ItemStack... stacks);
mods.pickuplimit.PickupLimit.simplePickupLimit('stone', 8, "You cannot carry any more stone", item('minecraft:stone'), item('minecraft:cobblestone'));
```

### Simple [OreDictIngredient](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#ore) Limits ###
```groovy
//mods.pickuplimit.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, OreDictIngredient... oreDictEntries);
mods.pickuplimit.PickupLimit.simplePickupLimit('precious_gems', 64, ore('gemDiamond'), ore('gemEmerald'));

//mods.pickuplimit.PickupLimit.simplePickupLimit(String groupName, int defaultLimit, String limitMessage OreDictIngredient... oreDictEntries);
mods.pickuplimit.PickupLimit.simplePickupLimit('precious_gems', 64, "You cannot carry any more gems", ore('gemDiamond'), ore('gemEmerald'));
```