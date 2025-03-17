# Pickup Limit Builder

The pickup limit builder is a method used to create highly customized limit groups. Most builder methods can be called multiple times, allowing very high degrees of control over how the specific limit group acts.

<br>

---

## Importing the Package

It might be required for you to import the package if you encounter any issues.

#### Crafttweaker

```zenscript
import mods.pickuplimits.PickupLimit;
import mods.pickuplimits.PickupLimitBuilder;
```

#### GroovyScript

```groovy
import mods.pickuplimits.PickupLimit
```

<br>

---

## Methods

Each of these limit builder methods do two things. First, they modify the object, then return the object itself. This means you can call each method on its own, or make one call where you append each piece of code to the builder object.

---

### Pickup Limit Builder

The pickup limit builder returns an empty `PickupLimitBuilder` object. The builder will not be registered until the [Build](https://github.com/Invadermonky/PickupLimits/wiki/Pickup-Limit-Builder/#building-the-limit-group) method is called. Each `groupName` must be unique for all defined limit groups.

> [!NOTE]
> A limit value of -1 will disable this group. It can be enabled using the [`addStagedLimitOverride`](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limit-Builder/game-stage-limit-override) method.

> [!CAUTION]
> All defined limit group names **MUST** be unique. Any identical group names will overwrite previous entries.

#### Crafttwaker
```zenscript
//mods.pickuplimits.PickupLimit.pickupLimitBuilder(String groupName, int defaultLimit)
mods.pickuplimits.PickupLimit.pickupLimitBuilder("gold_ore", 16)
```
#### GroovyScript
```groovy
//mods.pickuplimits.PickupLimit.pickupLimitBuilder(String groupName, int defaultLimit)
mods.pickuplimits.PickupLimit.pickupLimitBuilder("gold_ore", 16)
```

---

### Limit Builder

The Pickup Limit Builder extends [Limit Builder](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder). This means that all functionality available to the Limit Builder is also applicable to the Equipment Limit Builder.

Derived Methods Include:
- [`addStacks()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Adding-Items)
- [`setStackLimitFunction()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Stack-Limit-Value-Function)
- [`addEncumberedEffect()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Enucumbered-Effects)
- [`setLimitMessage()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Limit-Message)
- [`setLimitTooltip()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Limit-Tooltip)
- [`addArmorLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Armor-Limit-Adjustments)
- [`addBaubleLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Bauble-Limit-Adjustments)
- [`addEnchantmentLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Enchantment-Limit-Adjustments)
- [`addPotionLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Potion-Limit-Adjustments)
- [`addStagedLimitOverride()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Stage-Limit-Overrides)
- [`addStagedStackRemovals()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Staged-Item-Removals)

---

### Adding Items

In addition to ItemStacks, Pickup Limits support adding items via [IOreDictEntry](https://docs.blamejared.com/1.12/en/Vanilla/OreDict/IOreDictEntry/)/[OreDictIngredient](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#ore). Any ItemStack matching the passed ore dictionary will be registered with the limit group.

> [!NOTE]
> You can call the `addOreDict()` method as many times as needed in any order, so long as it is done before the `build()` command.

#### Crafttweaker
 ```zenscript
//addOreDict(IOreDictEntry... oreDictEntries)
addOreDict(<ore:oreGold>)
```

#### GroovyScript
 ```groovy
//addOreDict(OreDictIngredient... oreDictEntries)
addOreDict(ore("oreGold"))
```

---

### Dynamic Group Limit Adjustments

Should you wish to modify or expand the group limit maximum, you can use methods inherited from the [Limit Builder](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder) class.

- [`addArmorLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Armor-Limit-Adjustments)
- [`addBaubleLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Bauble-Limit-Adjustments)
- [`addEnchantmentLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Enchantment-Limit-Adjustments)
- [`addPotionLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Potion-Limit-Adjustments)
- [`addStagedLimitOverride()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Stage-Limit-Overrides)

---

### Staged Removals ###

You can define any [IOreDictEntry](https://docs.blamejared.com/1.12/en/Vanilla/OreDict/IOreDictEntry/)/[OreDictIngredient](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#ore) value you wish to remove from this group based on player stage. When the player reaches the specified stage, any defined item will be removed from the limit group.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

> [!TIP]
> Because pickup limit groups register items associated with ore dictionaries instead of registering the ore itself, individual ItemStacks that were added using ore dictionaries can be removed from the group using the Limit Builder's [`addStagedStackRemovals()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Staged-Item-Removals) method.

> [!NOTE]
> If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

#### Crafttweaker ####
```zenscript
//addStagedOreRemovals(String stageName, IOreDictEntry... oreDictEntries)
addStagedOreRemovals("stage_0", <ore:oreGold>)
```

#### GroovyScript ####
```groovy
//addStagedOreRemovals(String stageName, OreDictIngredient... oreDictEntries)
addStagedOreRemovals("stage_0", ore("oreGold"))
```

---

### Building the Limit Group ###

After you have completed any desired modifications, you will need to call this method to register the limit group.

#### Crafttweaker ####
```zenscript
build();
```

#### GroovyScript ####
```groovy
register()
```

<br>

---

# Example Usage #

## Crafttweaker ##
```zenscript
import mods.pickuplimits.PickupLimit;
import mods.pickuplimits.PickupLimitBuilder;

//#########################################
//  Potion Limit
//#########################################

//Defining two different limit groups means that players can carry a total of 8 potions at a
// time, but only 2 of those potions can be healing potions.

//Players can only carry 8 potions at a time
PickupLimit.pickupLimitBuilder("potions", 8)
    .addStacks(<minecraft:potion>)
    .setLimitMessage("You cannot carry any more potions")
    .build();

//Players can only carry 2 healing potions at a time
PickupLimit.pickupLimitBuilder("healing_potions", 2)
    .addStacks(
        <minecraft:potion>.withTag({Potion: "minecraft:healing"}),
        <minecraft:potion>.withTag({Potion: "minecraft:strong_healing"}))
    .setLimitMessage("You cannot carry any more Healing Potions")
    .build();

//#########################################
//  Diamond Tool Limit
//#########################################

//Players can only carry 1 diamond tool at a time. Wearing diamond armor increases this limit
// by 1 per diamond armor piece worn.
PickupLimit.pickupLimitBuilder("diamond_tools", 1)
    .addStacks(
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
import mods.pickuplimits.PickupLimit

//#########################################
//  Potion Limit
//#########################################

//Defining two different limit groups means that players can carry a total of 8 potions at a
// time, but only 2 of those potions can be healing potions.

//Players can only carry 8 potions at a time
PickupLimit.pickupLimitBuilder('potions', 8)
    .addStacks(item('minecraft:potion'))
    .setLimitMessage('You cannot carry any more potions')
    .register()

//Players can only carry 2 healing potions at a time
PickupLimit.pickupLimitBuilder('healing_potions', 2)
    .addStacks(
        item('minecraft:potion').withNbt([Potion: 'minecraft:healing']),
        item('minecraft:potion').withNbt([Potion: 'minecraft:strong_healing']))
    .setLimitMessage('You cannot carry any more Healing Potions')
    .register()

//#########################################
//  Diamond Tool Limit
//#########################################

//Players can only carry 1 diamond tool at a time. Wearing diamond armor increases this limit
// by 1 per diamond armor piece worn.
PickupLimit.pickupLimitBuilder('diamond_tools', 1)
    .addStacks(
        item('minecraft:diamond_axe:*'),
        item('minecraft:diamond_hoe:*'),
        item('minecraft:diamond_pickaxe:*'),
        item('minecraft:diamond_shovel:*'),
        item('minecraft:diamond_sword:*'))
    .addArmorLimitAdjustment(item('minecraft:diamond_helmet'), 1)
    .addArmorLimitAdjustment(item('minecraft:diamond_chestplate'), 1)
    .addArmorLimitAdjustment(item('minecraft:diamond_leggings'), 1)
    .addArmorLimitAdjustment(item('minecraft:diamond_boots'), 1)
    .register()
```