# Limit Builder

The Limit Builder is the core of the Pickup Limits mod. While non-functional on it's own, it provides access to a massive number of builder options that are used by all other limit groups.

<br>

===

## Importing the Package

While unlikely, should you encounter any issues you can import the package.

#### Crafttweaker
```zenscript
import mods.pickuplimits.ILimitBuilder;
```

<br>

---

## Methods

Each of these builder methods do two things. First, they modify the object, then return the object itself. This means you can call each method on its own, or make one call where you append each piece of code to the builder object.

---

### Adding [IItemStacks](https://docs.blamejared.com/1.12/en/Vanilla/Items/IItemStack/)/[ItemStacks](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#itemstack)

You can add ItemStacks to any Limit Group. Additional stacks can be included by separating them with a comma or using repeating `addStacks()` method calls.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

#### Crafttweaker
 ```zenscript
//addStacks(IItemStack... stacks)
addStacks(<minecraft:stone>, <minecraft:cobblestone>)
```

#### GroovyScript
 ```groovy
//addStacks(ItemStack... stacks)
addStacks(item('minecraft:stone'), item('minecraft:cobblestone'))
```

### Stack Limit Value Function

Limit value functions allow users to have complete control over the calculated limit value of any item that matches the limit group. The core of this functionality is the ILimitFunction which grants access to the Player, the queried ItemStack, and the ILimitGroup. Refer to their respective pages for more information.

- [ILimitFunction](https://github.com/Invadermonky/PickupLimits/wiki/ILimitFunction)
- [ILimitGroup](https://github.com/Invadermonky/PickupLimits/wiki/ILimitGroup)

> [!NOTE]
> This method can only be called once per builder.

> [!WARNING]
> This method overwrites all other limit calculation behavior. Should you want to use default group behavior, be sure to return the ```getDefaultLimitValue``` pulled from the group parameter.
> ```
> return group.getDefaultLimitValue(stack)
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
    return group.getDefaultLimitValue(stack);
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
    return group.getDefaultLimitValue(stack)
})
```

---

### Allowing Over-Limit

When using stack limit value functions, sometimes it is necessary to allow limit groups to exceed their max limit values. The `setAllowOverLimit()` method disables default limit group behavior such as dropping or unequipping the items.

> [!NOTE]
> This method can only be called once per builder.

#### Crafttweaker/GroovyScript
```groovy
setAllowOverLimit()
```

---

### Encumbered Effects

Encumbered Effects are potion effects that applied when a player exceeds a limit group. These are performed in lue of dropping or unequipping the items.

For example, you could create a limit group that only allows players to carry 64 cobblestone, and if the player goes over the limit, the are afflicted with slowness.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

#### Crafttweaker
 ```zenscript
//addEncumberedEffect(IPotion potion, int amplifier)
addEncumberedEffect(<potion:minecraft:slowness>, 1)
```

#### GroovyScript
 ```groovy
//addEncumberedEffect(Potion potion, int amplifier)
addEncumberedEffect(potion('potion:minecraft:slowness'), 1)
```

---

### Limit Message

You can define the message sent to the player whenever an item exceeds the limit group max limit. This method supports localization language keys or plain text. Including a `%s` in the text or translated string will also display the ItemStack display name. This method can only be called once. Subsequent calls will overwrite previous settings.

> [!NOTE]
> This method can only be called once per builder. Any subsequent calls will overwrite previous settings.

#### Crafttweaker/GroovyScript
```groovy
//setLimitMessage(String message)
setLimitMessage('your.translation.key')             //Set translation key in a lang file
setLimitMessage('You cannot carry any more %s')     //Includes ItemStack display name
setLimitMessage('You cannot carry any more stone')  //Does not include ItemStack display name
```

---

### Limit Tooltip

You can define item tooltips that will display on any item that belongs or is matched with this limit group. 

> [!NOTE]
> This method can only be called once per builder. Any subsequent calls will overwrite previous settings.

#### Crafttweaker/GroovyScript
```groovy
//setLimitTooltip(String tooltip)
setLimitTooltip('your.translation.key') //Set translation key in a lang file
setLimitTooltip('Carry Limit: %d')      //Includes group limit value (adjusted for player)
setLimitTooltip('Carry Limit: 64')      //Does not include group limit value
```

---

### Armor Limit Adjustments

You can define limit adjustments based on the player's currently equipped armors. A positive adjustment value will increase the group item limit and negative adjustment value will decrease the group item limit.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

#### Crafttweaker
```zenscript
//addArmorLimitAdjustment(IItemStack stack, int adjustment)
addArmorLimitAdjustment(<minecraft:iron_chestplate>, 8)
```

#### GroovyScript
```groovy
//addArmorLimitAdjustment(ItemStack stack, int adjustment)
addArmorLimitAdjustment(item('minecraft:iron_chestplate'), 8)
```

---

### Bauble Limit Adjustments

You can define limit adjustments based on the player's currently equipped baubles. A positive adjustment value will increase the group item limit and negative adjustment value will decrease the group item limit.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

> [!CAUTION]
> If the [Baubles](https://www.curseforge.com/minecraft/mc-mods/baubles) mod is not loaded, this method will not be registered.

#### Crafttweaker
```zenscript
//addBaubleLimitAdjustment(IItemStack stack, int adjustment)
addBaubleLimitAdjustment(<baubles:ring>, 8)
```

#### GroovyScript
```groovy
//addBaubleLimitAdjustment(ItemStack stack, int adjustment)
addBaubleLimitAdjustment(item('baubles:ring'), 8)
```

---

### Enchantment Limit Adjustments

You can define limit adjustments based on enchantments on the player's currently equipped items. This search includes both equipment and bauble slots. A positive adjustment value will increase the group item limit and negative adjustment value will decrease the group item limit.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

> [!NOTE]
> An amplifier value of -1 will allow this limit adjustment to activate for level of this potion effect.

#### Crafttweaker
```zenscript
//addEnchantmentLimitAdjustment(IEnchantmentDefinition enchantment, int level, int adjustment)
addEnchantmentLimitAdjustment(<enchantment:minecraft:unbreaking>, 2, 64)   // 2 level means this will only match items with Unbreaking II
addEnchantmentLimitAdjustment(<enchantment:minecraft:unbreaking>, -1, 64)  //-1 level means this will match any item with Unbreaking enchant
```

#### GroovyScript
```groovy
//addEnchantmentLimitAdjustment(Enchantment enchantment, int level, int adjustment)
addEnchantmentLimitAdjustment(enchantment('minecraft:unbreaking'), 2, 64)   // 2 level means this will only match items with Unbreaking II
addEnchantmentLimitAdjustment(enchantment('minecraft:unbreaking'), -1, 64)  //-1 level means this will match any item with Unbreaking enchant
```

---

### Potion Limit Adjustments

You can define limit adjustments based on the player's currently equipped potion effects. A positive adjustment value will increase the group item limit and negative adjustment value will decrease the group item limit.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

> [!NOTE]
> An amplifier value of -1 will allow this limit adjustment to activate for level of this potion effect.


#### Crafttweaker
```zenscript
//addPotionLimitAdjustment(IPotion potion, int amplifier, int adjustment)
addPotionLimitAdjustment(<potion:minecraft:strength>, 1, 64)    // 1 amplifier means this will only activate with Strength II
addPotionLimitAdjustment(<potion:minecraft:strength>, -1, 64)   //-1 amplifier means this will activate for any level of Strength
```

#### GroovyScript
```groovy
//addPotionLimitAdjustment(Potion potion, int amplifier, int adjustment)
addPotionLimitAdjustment(potion('minecraft:strength'), 1, 64)   // 1 amplifier means this will only activate with Strength II
addPotionLimitAdjustment(potion('minecraft:strength'), -1, 64)  //-1 amplifier means this will activate for any level of Strength
```

---

### Stage Limit Overrides

You can define group limit overrides depending on player game stage. This value will override the default limit if the player has the specified game stage.

You can use this method as many times as needed, but stages must registered in order of priority, lowest priority being registered first and highest priority registered last. The last registered stage will override any that precede it.

> [!NOTE]
> Using this method to define a limit override value of -1 will disable this group.

> [!IMPORTANT]
> You can use this method as many times as needed, but stages must registered in order of priority, lowest priority being registered first and highest priority registered last. The last registered stage will override any that precede it.

> [!CAUTION]
> If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

#### Crafttweaker/GroovyScript
```groovy
//addStagedLimitOverride(String stageName, int limitOverride)
addStagedLimitOverride("stage_0", 16)

//Ordered Example
addStagedLimitOverride("stage_0", 16)   //Players with stage_0 can carry 16 items from this group
addStagedLimitOverride("stage_2", 64)   //Players with stage_2 can carry 64 items from this group, overriding stage_0
addStagedLimitOverride("stage_1", 32)   //Players with stage_1 can carry 32 items from this group, overriding stage_0 and stage_2
```

---

### Staged Item Removals

You can define any ItemStack value you wish to remove from this group based on player stage. When the player reaches the specified stage, any defined item will be removed from the limit group.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

> [!CAUTION]
> If the [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) mod is not loaded, this method will not be registered.

#### Crafttweaker ####
```zenscript
//addStagedStackRemovals(String stageName, IItemStack... stacks)
addStagedStackRemovals("stage_0", <minecraft:gold_ore>)
```

#### GroovyScript ####
```groovy
//addStagedStackRemovals(String stageName, ItemStack... stacks)
addStagedStackRemovals("stage_0", item("minecraft:gold_ore"))
```
