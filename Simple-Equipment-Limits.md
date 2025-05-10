# Simple Equipment Limits
Simple Equipment Limit methods are for creating basic equipment limit groups. They can be defined using IIngredients or Enchantments. Simple limits cannot be modified after being defined.

> [!NOTE]
> Simple Equipment and Enchantment Limits will scan a player's armor slots, bauble slots, and offhand slot. Any item found that exceeds the equipment limit will be unequipped and placed in the player's inventory.

<br>

---

## Importing the Package
It might be required for you to import the package if you encounter any issues.

### Crafttweaker/GroovyScript
```groovy
import mods.pickuplimits.EquipmentLimit;
```

<br>

---

## Simple Equipment Limits

|   Parameter    |    Type    | Description                                                                                                                                                                                                     |
|:--------------:|:----------:|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  `groupName`   |  Required  | The name of this pickup group. This value must be unique for all defined limit groups. Duplicates will overwrite previous entries.                                                                              |
| `defaultLimit` |  Required  | The maximum limit for this group. Any items found that exceed this limit will be unequipped and placed in the player's inventory.                                                                               |
| `limitMessage` | *Optional* | A message that will display when items are unequipped or dropped. This can be a string or a translation key. Including a `%s` in the value will cause the ItemStack display name to be included in the message. |
|    `items`     |  Required  | Any items that you want added to this group. Additional items can be added by separating them with a comma.                                                                                                     |

### Crafttweaker

```zenscript
//mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit(String groupName, int defaultLimit, IIngredient... items);
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit("diamond_armor", 2, 
    <minecraft:diamond_helmet:*>, 
    <minecraft:diamond_chestplate:*>,
    <minecraft:diamond_leggings:*>, 
    <minecraft:diamond_boots:*>
 );

//mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit(String groupName, int defaultLimit, String message, IIngredient... items);
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit("diamond_armor", 2, 
    "your.translation.key",         //set this value in a lang file
    <minecraft:diamond_helmet:*>, 
    <minecraft:diamond_chestplate:*>, 
    <minecraft:diamond_leggings:*>, 
    <minecraft:diamond_boots:*>
); 
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit("diamond_armor", 2, "You can only equip two pieces of diamond armor", 
    <minecraft:diamond_helmet:*>,
    <minecraft:diamond_chestplate:*>,
    <minecraft:diamond_leggings:*>,
    <minecraft:diamond_boots:*>
);
```

### GroovyScript
```groovy
//mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit(String groupName, int defaultLimit, IIngredient... items);
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit('diamond_armor', 2, 
        item('minecraft:diamond_helmet:*'), 
        item('minecraft:diamond_chestplate:*'), 
        item('minecraft:diamond_leggings:*'), 
        item('minecraft:diamond_boots:*')
)

//mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit(String groupName, int defaultLimit, String message, IIngredient... items);
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit('diamond_armor', 2, 
        'your.translation.key',                 //set this value in a lang file
        item('minecraft:diamond_helmet:*'), 
        item('minecraft:diamond_chestplate:*'), 
        item('minecraft:diamond_leggings:*'), 
        item('minecraft:diamond_boots:*')
)
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit('diamond_armor', 2, 'You can only equip 2 pieces of diamond armor', 
        item('minecraft:diamond_helmet:*'), 
        item('minecraft:diamond_chestplate:*'), 
        item('minecraft:diamond_leggings:*'), 
        item('minecraft:diamond_boots:*')
)
```
<br>

---

## Simple [IEnchantmentDefinition](https://docs.blamejared.com/1.12/en/Vanilla/Brackets/Bracket_Enchantment/)/[Enchantment](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#enchantment) Limits

Simple enchantment limits have a few unique characteristics to be aware of. The limit count per item is based on a calculation that takes into account the number of enchantments on the item and the specific level of each enchant.

For example, if the limit is set using the Protection and Thorns enchantments, an Iron Chestplate with Protection III and Thorns II will have a limit value of 3 + 2 = 5.

|   Parameter    |    Type    | Description                                                                                                                                                                                                         |
|:--------------:|:----------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  `groupName`   |  Required  | The name of this pickup group. This value must be unique for all defined limit groups. Duplicates will overwrite previous entries.                                                                                  |
| `defaultLimit` |  Required  | The maximum limit for this group. Any items found that exceed this limit will be unequipped and placed in the player's inventory.                                                                                   |
| `limitMessage` | *Optional* | A message that will display when items are unequipped or are dropped. This can be a string or a translation key. Including a `%s` in the value will cause the ItemStack display name to be included in the message. |
| `enchantments` |  Required  | Any enchantments that you want added to this group. Additional Enchantments can be added by separating them with a comma.                                                                                           |

### Crafttweaker
```zenscript
//mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit(String groupName, int defaultLimit, IEnchantmentDefinition... enchantments);
mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit("protection", 8, <enchantment:minecraft:protection>);

//mods.pickuplimits.EquipmentLimitsimpleEnchantmentLimit(String groupName, int defaultLimit, String message, IEnchantmentDefinition ... enchantments);
mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit("protection", 8, "You can only equip up to 8 protection levels", <enchantment:minecraft:protection>);
```

### GroovyScript
```groovy
//mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit(String groupName, int defaultLimit, Enchantment... enchantments);
mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit('protection', 8, enchantment('minecraft:protection'));

//mods.pickuplimits.EquipmentLimitsimpleEnchantmentLimit(String groupName, int defaultLimit, String message, Enchantment... enchantments);
mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit('protection', 8, 'your.translation.key', enchantment('minecraft:protection')) //Set this in a lang file
mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit('protection', 8, 'You can only equip up to 8 levels of Protection', enchantment('minecraft:protection'));
```
<br>

---

## Equipped Enchanted Item Limit

There is one special equipment limit method used to create a custom predefined equipment limit. This limit matches any registered enchantment and restricts the number of enchanted items a player can have equipped at any given time.

The number of enchants on an item and the strength of said enchants is not used in the limit calculation. An Iron Chestplate with Protection III and Thorns II will only have a limit value of 1.

This limit group uses the group name "pickuplimits:equipped_enchant_limit". **DO NOT** overwrite this by adding another limit group with the same name.

|    Parameter    |    Type    | Description                                                                                                                                                                                                               |
|:---------------:|:----------:|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `defaultLimit`  |  Required  | The maximum limit for this group. Any items found that exceed this limit will be unequipped and placed in the player's inventory.                                                                                         |
| `limitMessage`  | *Optional* | A message that will display when items are unequipped or are dropped. This can be a plain string or a translation key. Including a `%s` in the value will cause the ItemStack display name to be included in the message. |
| `checkMainhand` |  Required  | This equipment limit group will also scan the player's main hand for enchanted items. If the limit is exceeded, the item will be dropped.                                                                                 |

> [!NOTE]
> If `checkMainhand` is set to true, the item held in the player's mainhand will be **DROPPED** into the world whenever the group limit is exceeded.

### Crafttweaker
```zenscript
//mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(int defaultLimit, boolean checkMainhand);
mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(2, false);

//mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(int defaultLimit, String message, boolean checkMainhand);
mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(2, "your.translation.key", false); //Set this in a lang file
mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(2, "You cannot equip any more enchanted items", false);
```

### GroovyScript
```groovy
//mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(int defaultLimit, boolean checkMainhand)
mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(2, false)

//mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(int defaultLimit, String message, boolean checkMainhand)
mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(2, 'your.translation.key', false) //Set this in a lang file
mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(2, 'You cannot equip any more enchanted items', false)
```