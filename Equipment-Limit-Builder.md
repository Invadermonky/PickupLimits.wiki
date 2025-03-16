# Equipment Limit Builder #

The equipment limit builder is a method used to create highly customized limit groups. Most builder methods can be called multiple times, allowing very high degrees of control over how the specific limit group acts.

> [!NOTE]
> Many of the code blocks on this page have been merged under the "Crafttweaker/GroovyScript" heading. This means that both scripting languages use the same syntax and are identical for that method.

<br>

---

## Importing the Package ##

It might be required for you to import the package if you encounter any issues.

#### Crafttweaker #### 

```zenscript
import mods.pickuplimits.EquipmentLimit;
import mods.pickuplimits.EquipmentLimitBuilder;
```

#### GroovyScript ####

```groovy
import mods.pickuplimits.EquipmentLimit
```

<br>

---

## Methods ##

Each of these limit builder methods do two things. First, they modify the object, then return the object itself. This means you can call each method on its own, or make one call where you append each piece of code to the builder object.

---

### Limit Builder ###

The limit builder returns an empty `LimitBuilder` object. The builder will not be registered until the [Build](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limit-Builder/#building-the-limit-group) method is called. Each `groupName` must be unique for all defined limit groups. 

> [!NOTE]
> A limit value of -1 will disable this group. It can be enabled using the [`addStageLimitOverride`](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limit-Builder/game-stage-limit-override) method.

> [!IMPORTANT]
> All defined limit group names **MUST** be unique. Any identical group names will overwrite previous entries.

#### Crafttwaker/GroovyScript ####
```groovy
//mods.pickuplimits.EquipmentLimit.equipmentLimitBuilder(String groupName, int defaultLimit)
mods.pickuplimits.EquipmentLimit.equipmentLimitBuilder("diamond_armor", 2)
```

---

### Adding Items and Enchantments ###

You can add ItemStacks or Enchantment values to the group. You can also use the `setMatchAnyEnchant()` to allow the limit group to match any enchantment.

> [!NOTE]
> You can call the `addStacks()` and `addEnchantments()` methods as many times as needed in any order, so long as it is done before the `build()` command.

> [!IMPORTANT]
> Due to the damageable nature of armor, ItemStacks added to equipment limit groups will have their durability (metadata) ignored when being compared.

> [!IMPORTANT]
> Calling the `setMatchAnyEnchant()` will override all other group enchantment behavior including Game Stage enchantment removals added with `addStagedEnchantRemovals()`. 

#### Crafttweaker ####
 ```zenscript
//addStacks(IItemStack... stacks)
addStacks(<minecraft:gold_ore>)

//addEnchantments(IEnchantmentDefinition... enchantments)
addEnchantments(<enchantment:minecraft:protection>)

//setMatchAnyEnchant()
setMatchAnyEnchant()
```

#### GroovyScript ####
 ```groovy
//addStacks(ItemStack... stacks)
addStacks(item('minecraft:gold_ore'))

//addEnchantments(Enchantment... enchantments)
addEnchantments(enchantment('minecraft:protection'))

//setMatchAnyEnchant()
setMatchAnyEnchant()
```

---

### Limit Calculation ###

Due to the nature of enchantments and how equipment limits handle them, there are a few options you can use that adjust how limit values are calculated.

Normally, limit groups will detect the number of enchants on each item and calculate the item limit value based on the group's enchant filters and enchantment level. An Iron Chestplate with Protection III and Thorns II will have an enchantment limit value of 3 + 2 = 5, provided both protection and thorns are set in the group enchants.

The ```setIgnoreEnchantmentLevel()``` method will set this specific group to ignore enchantment levels and instead just tally the number of matching enchants. The same Iron Chestplate listed above would then only have a limit value of 2, 1 limit value for protection and 1 limit value for thorns.

The ```setIgnoreItemEnchantmentCount()``` method allows you to bypass the checks for both enchantment level and total enchants on the item. Using this option would result in the same Iron Chestplate having a limit value of 1. 

> [!NOTE]
> These methods can only be called once per builder.

> [!IMPORTANT]
> Due to the nature of the ```setIgnoreItemEnchantmentCount()``` method, it has priority over, and is mutually exclusive to ```setIgnoreEnchantmentLevel()```.

#### Crafttweaker/GroovyScript ####
```groovy
setIgnoreEnchantmentLevel()

setIgnoreItemEnchantmentCount()
```

---

### Item Limit Value Function ###

Limit value functions allow users to have complete control over the calculated limit value of any item that matches the limit group. The core of this functionality is the ILimitFunction which grants access to the Player, the queried ItemStack, and the ILimitGroup. Refer to their respective pages for more information.

- [ILimitFunction](https://github.com/Invadermonky/PickupLimits/wiki/ILimitFunction)
- [ILimitGroup](https://github.com/Invadermonky/PickupLimits/wiki/ILimitGroup) 

> [!NOTE]
> This method can only be called once per builder.

> [!WARNING]
> This method overwrites all other limit calculation behavior. Should you want to use default group behavior, be sure to return the ```getStackLimitValue``` pulled from the group parameter.
> ```
> return group.getStackLimitValue(stack)
> ```

#### Crafttweaker ####
```zenscript
/*
setStackLimitFunction(function(player as IPlayer, stack as IItemStack, group as ILimitGroup) {
    //Do stuff
    return 0; //Return integer value
});
*/
setStackLimitFunction(function(player, stack, group) {
    return stack.maxDamage - stack.damage;
});
```

#### GroovyScript ####
```groovy
/*
setStackLimitFunction((EntityPlayer player, ItemStack stack, ILimitGroup group) -> {
    //Do stuff
    return 0 //Return integer value
})
*/
setStackLimitFunction((player, stack, group) -> {
    return stack.getMaxDamage() - stack.getItemDamage()
})
```

---

### Equipment Inventory Expansion ###

By default, equipment limits groups will only scan baubles and armor inventories. You can expand these checks by using the ```setCheckMainhand()``` and ```setCheckOffhand()``` methods.

The ```setCheckMainhand()``` method will also include whatever item is currently being held by the player. If the equipment limit is exceeded, the main hand item will be **DROPPED** into the world.

The ```setCheckOffhand()``` method includes the player's offhand slot when calculating the equipment limit. If the equipment limit is exceeded, the item will be inserted into the player's inventory or dropped into the world if the inventory is full.

> [!NOTE]
> These methods can only be called once per builder.

#### Crafttweaker/GroovyScript ####
```groovy
setCheckMainhand()

setCheckOffhand()
```

---

### Limit Message ###

You can define the message sent to the player whenever an item is unequipped due to an equipment group. This method supports localization language keys or plain text. Including a `%s` in the text string will also display the ItemStack display name. This method can only be called once. Subsequent calls will overwrite previous settings.

> [!NOTE]
> This method can only be called once per builder. Any subsequent calls will overwrite previous settings.

#### Crafttweaker/GroovyScript ####
```zenscript
//setLimitMessage(String)
// Plain Text
setLimitMessage("Item limit reached") //ItemStack display name not included
setLimitMessage("Cannot carry any more %s") //Includes ItemStack display name
// Translation Key
setLimitMessage("your.translation.key") //Set this value in a lang file
```

---

### Equipped Items Limit Adjustments ###

You can define limit adjustments based on the player's currently equipped items. This includes both equipment and bauble slots. A positive value will increase the group item limit and negative value will decrease the group item limit.

> [!NOTE]
> You can call the `addArmorLimitAdjustment()` and `addBaubleLimitAdjustment()` methods as many times as needed in any order, so long as it is done before the `build()` command.

> [!NOTE]
> If the [Baubles](https://www.curseforge.com/minecraft/mc-mods/baubles) mod is not loaded, the `addBaubleLimitAdjustment` method will not be registered.

#### Crafttweaker ####
```zenscript
//addArmorLimitAdjustment(IItemStack stack, int adjustment)
addArmorLimitAdjustment(<minecraft:iron_chestplate>, 8)

//addBaubleLimitAdjustment(IItemStack stack, int adjustment)
addBaubleLimitAdjustment(<baubles:ring>, 8)
```

#### GroovyScript ####
```groovy
//addArmorLimitAdjustment(ItemStack stack, int adjustment)
addArmorLimitAdjustment(item('minecraft:iron_chestplate'), 8)

//addBaubleLimitAdjustment(ItemStack stack, int adjustment)
addBaubleLimitAdjustment(item('baubles:ring'), 8)
```

---

### Game Stage Limit Override ###

You can define group limit overrides depending on player game stage. This value will override the default limit if the player has the specified game stage.

You can use this method as many times as needed, but stages must registered in order of priority, lowest priority being registered first and highest priority registered last. The last registered stage will override any that precede it.

> [!NOTE]
> Using this method to define a limit override value of -1 will disable this group.

> [!IMPORTANT]
> You can use this method as many times as needed, but stages must registered in order of priority, lowest priority being registered first and highest priority registered last. The last registered stage will override any that precede it.

> [!NOTE]
> If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

#### Crafttweaker/GroovyScript ####
```groovy
//addStageLimitOverride(String stageName, int limitOverride)
addStageLimitOverride("stage_0", 16)

//Ordered Example
addStageLimitOverride("stage_0", 16) //Players with stage_0 can carry 16 items from this group
addStageLimitOverride("stage_2", 64) //Players with stage_2 can carry 64 items from this group, overriding stage_0
addStageLimitOverride("stage_1", 32) //Players with stage_1 can carry 32 items from this group, overriding stage_0 and stage_2
```

---

### Staged Removals ###

You can define any ItemStack or Enchantment value you wish to remove from this group based on player stage. When the player reaches the specified stage, any defined item will be removed from the limit group.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

> [!NOTE]
> If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

#### Crafttweaker ####
```zenscript
//addStagedStackRemovals(String stageName, IItemStack... stacks)
addStagedStackRemovals("stage_0", <minecraft:gold_ore>)

//addStagedEnchantmentRemovals(String stageName, IEnchantmentDefinition... enchantments)
addStagedEnchantmentRemovals("stage_0", <enchantment:minecraft:protection>)
```

#### GroovyScript ####
```groovy
//addStagedStackRemovals(String stageName, ItemStack... stacks)
addStagedStackRemovals('stage_0', item('minecraft:gold_ore'))

//addStagedEnchantmentRemovals(String stageName, Enchantment... enchantments)
addStagedEnchantmentRemovals('stage_0', enchantment('minecraft:protection'))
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
    .addStageLimitOverride("attunement_1", 3)
    .addStageLimitOverride("attunement_2", 4)
    .build();
```

## GroovyScript ##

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
    .addStageLimitOverride('attunement_1', 3)
    .addStageLimitOverride('attunement_2', 4)
    .register();
```
