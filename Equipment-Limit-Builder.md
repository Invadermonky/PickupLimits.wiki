# Equipment Limit Builder

The equipment limit builder is a method used to create highly customized limit groups. Most builder methods can be called multiple times, allowing very high degrees of control over limit group rules.

> [!NOTE]
> Some of the code blocks on this page have been merged under the "Crafttweaker/GroovyScript" heading. This means that both scripting languages use the same syntax and are identical for that method.

<br>

---

## Importing the Package

It might be required for you to import the package if you encounter any issues.

#### Crafttweaker

```zenscript
import mods.pickuplimits.EquipmentLimit;
import mods.pickuplimits.EquipmentLimitBuilder;
```

#### GroovyScript 

```groovy
import mods.pickuplimits.EquipmentLimit
```

<br>

---

## Methods

Each of these limit builder methods do two things. First, they modify the object, then return the object itself. This means you can call each method on its own, or make one call where you append each piece of code to the builder object.

---

### Equipment Limit Builder

The equipment limit builder returns an empty `EquipmentLimitBuilder` object. The builder will not be registered until the [Build](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limit-Builder/#building-the-limit-group) method is called. Each `groupName` must be unique for all defined limit groups. 

> [!NOTE]
> A limit value of -1 will disable this group. It can be enabled using the [`addStagedLimitOverride`](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limit-Builder/game-stage-limit-override) method.

> [!CAUTION]
> All defined limit group names **MUST** be unique. Any identical group names will overwrite previous entries.

#### Crafttwaker/GroovyScript 
```groovy
//mods.pickuplimits.EquipmentLimit.equipmentLimitBuilder(String groupName, int defaultLimit)
mods.pickuplimits.EquipmentLimit.equipmentLimitBuilder("diamond_armor", 2)
```

---

### Limit Builder

The Equipment Limit Builder extends [Limit Builder](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder). This means that all functionality available to the Limit Builder is also applicable to the Equipment Limit Builder.

Derived Methods Include:
- [`addItems()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Adding-Items)
- [`setStackLimitFunction()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Stack-Limit-Value-Function)
- [`setAllowOverLimit()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Allowing-Over-Limit)
- [`addEncumberedEffect()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Enucumbered-Effects)
- [`setLimitMessage()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Limit-Message)
- [`setLimitTooltip()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Limit-Tooltip)
- [`addArmorLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Armor-Limit-Adjustments)
- [`addBaubleLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Bauble-Limit-Adjustments)
- [`addEnchantmentLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Enchantment-Limit-Adjustments)
- [`addPotionLimitAdjustment()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Potion-Limit-Adjustments)
- [`addStagedLimitOverride()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Stage-Limit-Overrides)
- [`addStagedItemRemovals()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Staged-Item-Removals)

> [!IMPORTANT]
> Due to the damageable nature of armor, items added the limit group using `addItems()` will need a wildcard metadata value to function correctly.
> 
> Within the equipment limit group logic, `minecraft:diamond_chestplate` will need to be registered as `minecraft:diamond_chestplate:*` to account for all metadata values. 

---

### Adding Enchantments

You can add Enchantment values to Equipment Limit groups. Using the `setMatchAnyEnchant()` will allow the limit group to match any enchantment.

> [!NOTE]
> You can call the `addEnchantments()` method as many times as needed in any order, so long as it is done before the `build()` command.

> [!IMPORTANT]
> Calling the `setMatchAnyEnchant()` will override all other group enchantment behavior. This includes Game Stage enchantment removals added with `addStagedEnchantRemovals()`.

#### Crafttweaker
 ```zenscript
//addEnchantments(IEnchantmentDefinition... enchantments)
addEnchantments(<enchantment:minecraft:protection>)

//setMatchAnyEnchant()
setMatchAnyEnchant()
```

#### GroovyScript
 ```groovy
//addEnchantments(Enchantment... enchantments)
addEnchantments(enchantment('minecraft:protection'))

//setMatchAnyEnchant()
setMatchAnyEnchant()
```

---

### Limit Calculation

Due to the nature of enchantments and how equipment limits handle them, there are a few options you can use that adjust how limit values are calculated.

Normally, limit groups will detect the number of enchants on each item and calculate the item limit value based on the group's enchant filters and enchantment level. An Iron Chestplate with Protection III and Thorns II will have an enchantment limit value of 3 + 2 = 5, provided both protection and thorns are set in the group enchants.

The ```setIgnoreEnchantmentLevel()``` method will set this specific group to ignore enchantment levels and instead tally the number of matching enchants. The same Iron Chestplate listed above would then only have a limit value of 1 + 1 = 2, 1 limit value for protection and 1 limit value for thorns.

The ```setIgnoreItemEnchantmentCount()``` method allows you to bypass the checks for both enchantment level and total enchants on the item. Using this option would result in the same Iron Chestplate having a limit value of 1. 

> [!NOTE]
> These methods can only be called once per builder.

> [!IMPORTANT]
> Due to the nature of the ```setIgnoreItemEnchantmentCount()``` method, it has priority over, and is mutually exclusive to ```setIgnoreEnchantmentLevel()```.

#### Crafttweaker/GroovyScript
```groovy
setIgnoreEnchantmentLevel()

setIgnoreItemEnchantmentCount()
```

---

### Item Limit Value Function

Should you wish to have even more control over the limit value of specific items or even create custom effects, you can use the [`setStackLimitFunction()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Stack-Limit-Value-Function) method.

---

### Equipment Inventory Expansion

By default, equipment limits groups will only scan baubles and armor inventories. You can expand these checks by using the ```setCheckMainhand()``` and ```setCheckOffhand()``` methods.

The ```setCheckMainhand()``` method will also include whatever item is currently being held by the player. If the equipment limit is exceeded, the main hand item will be **DROPPED** into the world.

The ```setCheckOffhand()``` method includes the player's offhand slot when calculating the equipment limit. If the equipment limit is exceeded, the item will be inserted into the player's inventory or dropped into the world if the inventory is full.

> [!NOTE]
> These methods can only be called once per builder.

#### Crafttweaker/GroovyScript
```groovy
setCheckMainhand()

setCheckOffhand()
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

### Staged Removals

You can define Enchantment values you wish to remove from this group based on player stage. When the player reaches the specified stage, any defined item will be removed from the limit group.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

> [!NOTE]
> ItemStacks can be removed from the group using the Limit Builder's [`addStagedStackRemovals()`](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder/Staged-Item-Removals) method.

> [!NOTE]
> If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

#### Crafttweaker
```zenscript
//addStagedEnchantmentRemovals(String stageName, IEnchantmentDefinition... enchantments)
addStagedEnchantmentRemovals("stage_0", <enchantment:minecraft:protection>)
```

#### GroovyScript
```groovy
//addStagedEnchantmentRemovals(String stageName, Enchantment... enchantments)
addStagedEnchantmentRemovals('stage_0', enchantment('minecraft:protection'))
```

---

### Building the Limit Group

After you have completed any desired modifications, you will need to call this method to register the limit group.

#### Crafttweaker
```zenscript
build();
```

#### GroovyScript
```groovy
register()
```

<br>

---

# Example Usage

## Crafttweaker
```zenscript
import mods.pickuplimits.EquipmentLimit;
import mods.pickuplimits.EquipmentLimitBuilder;

//#########################################
//  D&D Attunement Limits
//#########################################

//Player can only equip 2 enchanted items at a time. Each piece of gold armor increases the 
// limit by 1. Gaining attunement stages also increases the equippable limit.

EquipmentLimit.equipmentLimitBuilder("item_attunement", 2)
    .setMatchAnyEnchant()
    .setIgnoreItemEnchantmentCount()
    .setCheckMainhand()
    .setCheckOffhand()
    .addArmorLimitAdjustment(<minecraft:golden_boots>, 1)
    .addArmorLimitAdjustment(<minecraft:golden_chestplate>, 1)
    .addArmorLimitAdjustment(<minecraft:golden_leggings>, 1)
    .addArmorLimitAdjustment(<minecraft:golden_boots>, 1)
    .addStagedLimitOverride("attunement_1", 3)
    .addStagedLimitOverride("attunement_2", 4)
    .build();
```

## GroovyScript

```groovy
import mods.pickuplimits.EquipmentLimit

//#########################################
//  D&D Attunement Limits
//#########################################

//Player can only equip 2 enchanted items at a time. Each piece of gold armor increases the 
// limit by 1. Gaining attunement stages also increases the equippable limit.

EquipmentLimit.equipmentLimitBuilder('item_attunement', 2)
    .setMatchAnyEnchant()
    .setIgnoreItemEnchantmentCount()
    .setCheckMainhand()
    .setCheckOffhand()
    .addArmorLimitAdjustment(item('minecraft:golden_boots'), 1)
    .addArmorLimitAdjustment(item('minecraft:golden_chestplate'), 1)
    .addArmorLimitAdjustment(item('minecraft:golden_leggings'), 1)
    .addArmorLimitAdjustment(item('minecraft:golden_boots'), 1)
    .addStagedLimitOverride('attunement_1', 3)
    .addStagedLimitOverride('attunement_2', 4)
    .register();
```
