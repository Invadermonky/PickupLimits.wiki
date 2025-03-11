# Crafttweaker #

Pickup Limit's Crafttweaker integration features two ways to create a limit group, simple limit methods and the limit builder.

---

# Simple Limits #

Simple limit methods are for creating basic limit groups. They can be defined using IItemStacks or IOreDictEntries. The limit cannot be modified after being defined. Each `groupName` must be unique for all defined limit groups.

```zenscript
//mods.pickuplimit.PickupLimit.newSimpleLimit(String groupName, int defaultLimit, IItemStack... stacks);
mods.pickuplimit.PickupLimit.newSimpleLimit("stone", 8, <minecraft:stone>, <minecraft:cobblestone>);

//mods.pickuplimit.PickupLimit.newSimpleLimit(String groupName, int defaultLimit, IOreDictEntry... oreDictEntries);
mods.pickuplimit.PickupLimit.newSimpleLimit("precious_ores", 64, <ore:oreGold>, <ore:oreLapis>, <ore:oreDiamond>, <ore:oreEmerald>);
```
---

# Limit Builder #
## Importing the Package ##

It might be required for you to import the package if you encounter any issues (like casting an Array).

`import mods.pickuplimit.PickupLimitBuilder;`

## Zen Methods ##

Each of these methods does two things, First, it modifies the object, then it returns the object itself. This means you can call each method on its own, or make one call where you append each piece of code to the builder object.

### Limit Builder ###

The limit builder returns an empty `LimitBuilder` object. The builder will not be registered until the `.build()` method is called. Each `groupName` must be unique for all defined limit groups. A limit value of -1 will disable this group (useful for gamestage shenanigans).

```zenscript
//mods.pickuplimit.PickupLimit.newLimit(String groupName, int defaultLimit);
mods.pickuplimit.PickupLimit.newLimit("gold_ore", 16);
```

### Adding Items ###

You can add IItemStacks or IOreDictEntries to the group. These methods can be called as many times as needed in any order.

 ```zenscript
//addStacksToGroup(IItemStack... stacks);
addStacksToGroup(<minecraft:gold_ore>);

//addOreDictToGroup(IOreDictEntry... oreDictEntries);
addOreDictToGroup(<ore:oreGold>);
```

### Pickup Message ###

You can define the message sent to the player whenever a pickup fails or an item is dropped from the player's inventory. This method supports localization language keys or plain text. Including a `%s` in the text string will also display the IItemStack display name. This method can only be called once. Subsequent calls will overwrite previous settings.

```zenscript
//setPickupLimitMessage(String message);
setPickupLimitMessage("Item limit reached"); //ItemStack display name not included
  //or
setPickupLimitMessage("Cannot carry any more %s"); //Includes ItemStack display name
```

### Equipped Items Limit Adjustments ###

You can define limit adjustments based on the player's currently equipped items. A positive value will increase the group item limit and negative value will decrease the group item limit. 

You can also define limit adjustments based on currently equipped baubles. If the [Baubles](https://www.curseforge.com/minecraft/mc-mods/baubles) mod is not loaded, the `addBaubleLimitAdjustment` method will not be registered.

You can call either of these methods as many times as needed in any order.

```zenscript
//addArmorLimitAdjustment(IItemStack stack, int adjustment);
addArmorLimitAdjustment(<minecraft:iron_chestplate>, 8);

//addBaubleLimitAdjustment(IItemStack stack, int adjustment);
addBaubleLimitAdjustment(<baubles:ring>, 8);
```

### Stage Limit Override ###

You can define group limit overrides depending on player game stage. This value will override the default limit if the player has the specified gamestage. A limit override value of -1 will disable this group's limit (useful for GameStage shenanigans).

You can use this method as many times as needed, but stages must registered in order of priority, lowest priority being registered first and highest priority registered last. The last registered stage will override any that precede it.

If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

```zenscript
//addStageLimitOverride(String stageName, int limitOverride);
addStageLimitOverride("stage_0", 32);

//Example
addStageLimitOverride("stage_0", 16); //Players with stage_0 can carry 16 items from this group
addStageLimitOverride("stage_2", 64); //Players with stage_2 can carry 64 items from this group, overriding stage_0
addStageLimitOverride("stage_1", 48); //Players with stage_1 can carry 32 items from this group, overriding stage_0 and stage_2
```

### Staged Removals ###

You can define any IItemStack you wish to remove from this group if the player has the specified stage. Any defined item will be removed from the limit group. You can this method as many times as needed in any order.

If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

```zenscript
//addStagedStackRemovals(String stageName, IItemStack... stacks);
addStagedStackRemovals("stage_0", <minecraft:gold_ore>);

//addStagedOreRemovals(String stageName, IOreDictEntry... oreDictEntries);
addStagedOreRemovals("stage_0", <ore:oreGold>);
```

### Building the Limit Group ###

After you have completed any desired modifications, you will need to call this method to actually register the limit group.

```zenscript
//build();
build();
```

---

# Example Usage #
```zenscript
import mods.pickuplimit.PickupLimit;

//#########################################
//  Potion Limit
//#########################################

//Defining two different limit groups means that players can carry a total of 8 potions at a time, but only 2 of those potions can be healing potions.

//Players can only carry 8 potions at a time
PickupLimit.newLimit("potions", 8)
    .addStacksToGroup(<minecraft:potion>)
    .setPickupLimitMessage("You cannot carry any more potions")
    .build();

//Players can only carry 2 healing potions at a time
PickupLimit.newLimit("healing_potions", 2)
    .addStacksToGroup(
        <minecraft:potion>.withTag({Potion: "minecraft:healing"}),
        <minecraft:potion>.withTag({Potion: "minecraft:strong_healing"}))
    .setPickupLimitMessage("You cannot carry any more Healing Potions")
    .build();

//#########################################
//  Diamond Tool Limit
//#########################################

//Players can only carry 1 diamond tool at a time. Wearing diamond armor increases this limit by 1 per diamond armor piece worn.
PickupLimit.newLimit("diamond_tools", 1)
    .addStacksToGroup(
        <minecraft:diamond_axe:*>,
        <minecraft:diamond_hoe:*>,
        <minecraft:diamond_pickaxe:*>,
        <minecraft:diamond_shovel:*>,
        <minecraft:diamond_sword:*>)
    .addArmorLimitAdjustment(<minecraft:diamond_helmet>, 1)
    .addArmorLimitAdjustment(<minecraft:diamond_chestplate>, 1)
    .addArmorLimitAdjustment(<minecraft:diamond_leggings>, 1)
    .addArmorLimitAdjustment(<minecraft:diamond_boots>, 1)
    .build();
```