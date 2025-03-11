# Crafttweaker and GroovyScript #

Pickup Limit's Crafttweaker and GroovyScript integration features two ways to create limit groups, [Simple Limit Methods](https://github.com/Invadermonky/PickupLimit/wiki/Home/#simple-limits) and the [Limit Builder](https://github.com/Invadermonky/PickupLimit/wiki/Home/#limit-builder).

---

# Simple Limits #

Simple limit methods are for creating basic limit groups. They can be defined using ItemStacks or OreDictionary values. Simple limits cannot be modified after being defined. Each `groupName` must be unique for all defined limit groups.

#### Crafttweaker ####
```zenscript
//mods.pickuplimit.PickupLimit.newSimpleLimit(String groupName, int defaultLimit, IItemStack... stacks);
mods.pickuplimit.PickupLimit.newSimpleLimit("stone", 8, <minecraft:stone>, <minecraft:cobblestone>);

//mods.pickuplimit.PickupLimit.newSimpleLimit(String groupName, int defaultLimit, IOreDictEntry... oreDictEntries);
mods.pickuplimit.PickupLimit.newSimpleLimit("precious_ores", 64, <ore:oreGold>, <ore:oreLapis>, <ore:oreDiamond>, <ore:oreEmerald>);
```

#### Groovyscript ####
```groovy
//mods.pickuplimit.PickupLimit.newSimpleLimit(String groupName, int defaultLimit, ItemStack... stacks);
mods.pickuplimit.PickupLimit.newSimpleLimit("stone", 8, item("minecraft:stone"), item("minecraft:cobblestone"));

//mods.pickuplimit.PickupLimit.newSimpleLimit(String groupName, int defaultLimit, OreDictIngredient... oreDictEntries);
mods.pickuplimit.PickupLimit.newSimpleLimit("precious_ores", 64, ore("oreGold"), ore("oreLapis"), ore("oreDiamond"), ore("oreEmerald"));
```

---

# Limit Builder #
## Importing the Package ##

When using Crafttweaker, it might be required for you to import the package if you encounter any issues (like casting an Array).

`import mods.pickuplimit.PickupLimitBuilder;`

## Methods ##

Each of these limit builder methods do two things. First, they modify the object, then return the object itself. This means you can call each method on its own, or make one call where you append each piece of code to the builder object.

---
### Limit Builder ###

The limit builder returns an empty `LimitBuilder` object. The builder will not be registered until the [Build](https://github.com/Invadermonky/PickupLimit/wiki/Home/#building-the-limit-group) method is called. Each `groupName` must be unique for all defined limit groups. A limit value of -1 will disable this group (useful for GameStage shenanigans).

#### Crafttwaker ####
```zenscript
//mods.pickuplimit.PickupLimit.newLimit(String groupName, int defaultLimit);
mods.pickuplimit.PickupLimit.newLimit("gold_ore", 16);
```
#### GroovyScript ###
```groovy
//mods.pickuplimit.PickupLimit.newLimit(String groupName, int defaultLimit);
mods.pickuplimit.PickupLimit.newLimit("gold_ore", 16);
```

---
### Adding Items ###

You can add ItemStacks or OreDictionary values to the group. These methods can be called as many times as needed in any order.

#### Crafttweaker ####
 ```zenscript
//addStacksToGroup(IItemStack... stacks);
addStacksToGroup(<minecraft:gold_ore>);

//addOreDictToGroup(IOreDictEntry... oreDictEntries);
addOreDictToGroup(<ore:oreGold>);
```

#### GroovyScript ####
 ```groovy
//addStacksToGroup(ItemStack... stacks);
addStacksToGroup(item("minecraft:gold_ore"));

//addOreDictToGroup(OreDictIngredient... oreDictEntries);
addOreDictToGroup(ore("oreGold"));
```

---
### Pickup Message ###

You can define the message sent to the player whenever a pickup fails or an item is dropped from the player's inventory. This method supports localization language keys or plain text. Including a `%s` in the text string will also display the ItemStack display name. This method can only be called once. Subsequent calls will overwrite previous settings.

#### Crafttweaker ####
```zenscript
//setPickupLimitMessage(String message);
setPickupLimitMessage("Item limit reached"); //ItemStack display name not included
  //or
setPickupLimitMessage("Cannot carry any more %s"); //Includes ItemStack display name
```

#### GroovyScript ####
```groovy
//setPickupLimitMessage(String message);
setPickupLimitMessage("Item limit reached"); //ItemStack display name not included
  //or
setPickupLimitMessage("Cannot carry any more %s"); //Includes ItemStack display name
```

---
### Equipped Items Limit Adjustments ###

You can define limit adjustments based on the player's currently equipped items. A positive value will increase the group item limit and negative value will decrease the group item limit. 

You can also define limit adjustments based on currently equipped baubles. If the [Baubles](https://www.curseforge.com/minecraft/mc-mods/baubles) mod is not loaded, the `addBaubleLimitAdjustment` method will not be registered.

You can call either of these methods as many times as needed in any order.

#### Crafttweaker ####
```zenscript
//addArmorLimitAdjustment(IItemStack stack, int adjustment);
addArmorLimitAdjustment(<minecraft:iron_chestplate>, 8);

//addBaubleLimitAdjustment(IItemStack stack, int adjustment);
addBaubleLimitAdjustment(<baubles:ring>, 8);
```

#### GroovyScript ####
```groovy
//addArmorLimitAdjustment(ItemStack stack, int adjustment);
addArmorLimitAdjustment(item("minecraft:iron_chestplate"), 8);

//addBaubleLimitAdjustment(ItemStack stack, int adjustment);
addBaubleLimitAdjustment(item("baubles:ring"), 8);
```

---
### Game Stage Limit Override ###

You can define group limit overrides depending on player game stage. This value will override the default limit if the player has the specified gamestage. A limit override value of -1 will disable this group's limit (useful for GameStage shenanigans).

You can use this method as many times as needed, but stages must registered in order of priority, lowest priority being registered first and highest priority registered last. The last registered stage will override any that precede it.

If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

#### Crafttweaker ####
```zenscript
//addStageLimitOverride(String stageName, int limitOverride);
addStageLimitOverride("stage_0", 32);

//Example
addStageLimitOverride("stage_0", 16); //Players with stage_0 can carry 16 items from this group
addStageLimitOverride("stage_2", 64); //Players with stage_2 can carry 64 items from this group, overriding stage_0
addStageLimitOverride("stage_1", 48); //Players with stage_1 can carry 32 items from this group, overriding stage_0 and stage_2
```

#### GroovyScript ####
```groovy
//addStageLimitOverride(String stageName, int limitOverride);
addStageLimitOverride("stage_0", 32);

//Example
addStageLimitOverride("stage_0", 16); //Players with stage_0 can carry 16 items from this group
addStageLimitOverride("stage_2", 64); //Players with stage_2 can carry 64 items from this group, overriding stage_0
addStageLimitOverride("stage_1", 48); //Players with stage_1 can carry 32 items from this group, overriding stage_0 and stage_2
```

---
### Staged Removals ###

You can define any ItemStack or Ore Dictionary value you wish to remove from this group based on player stage. When the player reaches the specified stage, any defined item will be removed from the limit group. You can this method as many times as needed in any order.

If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

#### Crafttweaker ####
```zenscript
//addStagedStackRemovals(String stageName, IItemStack... stacks);
addStagedStackRemovals("stage_0", <minecraft:gold_ore>);

//addStagedOreRemovals(String stageName, IOreDictEntry... oreDictEntries);
addStagedOreRemovals("stage_0", <ore:oreGold>);
```

#### GroovyScript ####
```groovy
//addStagedStackRemovals(String stageName, ItemStack... stacks);
addStagedStackRemovals("stage_0", item("minecraft:gold_ore"));

//addStagedOreRemovals(String stageName, OreDictIngredient... oreDictEntries);
addStagedOreRemovals("stage_0", ore("oreGold"));
```

---
### Building the Limit Group ###

After you have completed any desired modifications, you will need to call this method to actually register the limit group.

#### Crafttweaker ####
```zenscript
//build();
build();
```

#### GroovyScript ####
```groovy
//register();
register();
```

---

# Example Usage #

## Crafttweaker ##
```zenscript
import mods.pickuplimit.PickupLimit;
import mods.pickuplimit.PickupLimitBuilder;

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

## GroovyScript ##
```groovy
import mods.pickuplimit.PickupLimit

//#########################################
//  Potion Limit
//#########################################

//Defining two different limit groups means that players can carry a total of 8 potions at a time, but only 2 of those potions can be healing potions.

//Players can only carry 8 potions at a time
PickupLimit.newLimit("potions", 8)
    .addStacksToGroup(item("minecraft:potion"))
    .setPickupLimitMessage("You cannot carry any more potions")
    .register()

//Players can only carry 2 healing potions at a time
PickupLimit.newLimit("healing_potions", 2)
    .addStacksToGroup(
        item("minecraft:potion").withNbt({Potion: "minecraft:healing"}),
        item("minecraft:potion").withNbt({Potion: "minecraft:strong_healing"}))
    .setPickupLimitMessage("You cannot carry any more Healing Potions")
    .register()

//#########################################
//  Diamond Tool Limit
//#########################################

//Players can only carry 1 diamond tool at a time. Wearing diamond armor increases this limit by 1 per diamond armor piece worn.
PickupLimit.newLimit("diamond_tools", 1)
    .addStacksToGroup(
        item("minecraft:diamond_axe:*"),
        item("minecraft:diamond_hoe:*"),
        item("minecraft:diamond_pickaxe:*"),
        item("minecraft:diamond_shovel:*"),
        item("minecraft:diamond_sword:*"))
    .addArmorLimitAdjustment(item("minecraft:diamond_helmet"), 1)
    .addArmorLimitAdjustment(item("minecraft:diamond_chestplate"), 1)
    .addArmorLimitAdjustment(item("minecraft:diamond_leggings"), 1)
    .addArmorLimitAdjustment(item("minecraft:diamond_boots"), 1)
    .register()
```