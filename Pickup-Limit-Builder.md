# Pickup Limit Builder

The pickup limit builder is a method used to create customizable limit groups. Most builder methods can be called multiple times, allowing very high degrees of control over limit group rules.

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

The pickup limit builder returns an empty `PickupLimitBuilder` object. The builder will not be registered until the [Build](https://github.com/Invadermonky/PickupLimits/wiki/Pickup-Limit-Builder/#building-the-limit-group) method is called.

> [!NOTE]
> A limit value of -1 will disable this group. It can be enabled at another time using the [`addStagedLimitOverride`](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limit-Builder/game-stage-limit-override) method.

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

The Pickup Limit Builder extends [Limit Builder](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder). This means that all functionality available to the Limit Builder is also applicable to the Pickup Limit Builder.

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

---

### Adding Items

To add items to Limit Groups, use the `additems()` method inherited from the [Limit Builder](https://github.com/Invadermonky/PickupLimits/wiki/Limit-Builder) class.

> [!NOTE]
> You can call this method as many times as needed in any order, so long as it is done before the `build()` command.

#### Crafttweaker
 ```zenscript
//addItems(IIngredient... items)
addItems(<minecraft:stone:*>, <ore:cobblestone>)
```

#### GroovyScript
 ```groovy
//addItems(IIngredient... items)
addItems(item('minecraft:stone:*'), ore("cobblestone"))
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