# Simple Equipment Limits

---

## Equipped Item Limit
Equipment limit groups can be used to restrict the number of pieces of armor a player can wear at a time.

This example prevents players from equipping more than two pieces of diamond armor at once.

### Crafttweaker
```zenscript
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit("diamondArmor", 2, 
    <minecraft:diamond_helmet:*>,
    <minecraft:diamond_chestplate:*>,
    <minecraft:diamond_leggings:*>,
    <minecraft:diamond_boots:*>
);
```

### GroovyScript
```groovy
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit("diamondArmor", 2, 
    item('minecraft:diamond_helmet:*'),
    item('minecraft:diamond_chestplate:*'),
    item('minecraft:diamond_leggings:*'),
    item('minecraft:diamond_boots:*')
)
```
<br>

---

## Equipped Bauble Limit
Equipment limits can also be used to restrict the number or type of baubles a player can equip.

This example prevents players from equipping more than one potion ring at a time.
### Crafttweaker
```zenscript
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit("potionRing", 1, <potionfingers:ring:1>);
```
### GroovyScript
```groovy
mods.pickuplimits.EquipmentLimit.simpleEquipmentLimit("potionRing", 1, item('potionfingers:ring:1'))
```
<br>

---

## Equipped Enchantment Limit
Equipment limits can be used to control the power of enchantments on items.

This example prevents players from equipping pieces of armor whose combined Protection enchantment level is higher than 8.
### Crafttweaker
```zenscript
mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit("overProtected", 8, <enchantment:minecraft:protection>);
```
### GroovyScript
```groovy
mods.pickuplimits.EquipmentLimit.simpleEnchantmentLimit("overProtected", 8, enchantment('minecraft:protection'))
```
<br>

---

## Enchanted Item Limit
Enchanted item limits is a general equipped enchanted item limit.

This example prevents the player from equipping more than 3 enchanted items at a time, not including mainhand items.
### Crafttweaker
```zenscript
mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(3, "You cannot equip any more enchanted items", false);
```
### GroovyScript
```groovy
mods.pickuplimits.EquipmentLimit.equippedEnchantedItemLimit(3, "You cannot equip any more enchanted items", false)
```
