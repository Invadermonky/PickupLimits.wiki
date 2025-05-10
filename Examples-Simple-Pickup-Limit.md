# Simple Pickup Limit Examples
> [!NOTE]
> The examples shown here use hardcoded limit group messages for clarity. It is advised to use language keys for proper localization whenever possible.

---

## Item Limit
One of the simplest uses for limit groups is to restrict how many of a specific item players are allowed to pickup or carry at one time.

This example restricts the number of gemstones (Diamonds and Emeralds) a player can carry.

### Crafttweaker
```zenscript
//The player can only carry 32 diamonds or emeralds at once
mods.pickuplimits.PickupLimit.simplePickupLimit("gemstones", 32, "Gemstones are spilling out of your pockets", 
    <ore:gemDiamond>,
    <ore:gemEmerald>
);
```

### GroovyScript
```groovy
//The player can only carry 32 diamonds or emeralds at once
mods.pickuplimits.PickupLimit.simplePickupLimit("gemstones", 32, "Gemstones are spilling out of your pockets",
        ore('gemDiamond'),
        ore('gemEmerald')
)
```
<br>

---

## Pickup Denial
You can also use limit groups to prevent the player from picking up and carrying items.

This example prevents players from picking up Magma Blocks entirely.

### Crafttweaker
```zenscript
//Entering a blank message string will remove any message from displaying when the item is dropped or fails to be picked up
mods.pickuplimits.PickupLimit.simplePickupLimit("tooHot", 0, "", <minecraft:magma>);
```
### GroovyScript
```groovy
//Entering a blank message string will remove any message from displaying when the item is dropped or fails to be picked up
mods.pickuplimits.PickupLimit.simplePickupLimit("tooHot", 0, "", item('minecraft:magma'))
```
<br>

---

## Interacting Limits
Limit groups can interact with one another, allowing the creation of multiple limit groups that overlap, with preference given to the smallest limit for that particular item.

This example restricts the number of potions a player can carry in two ways.
1. Players can only carry up to 6 potions at once
2. Only 2 of these 6 potions can be healing potions

### Crafttweaker
```zenscript
//The player is only allowed to carry 6 potions at once. This incluces normal, splash and lingering potions.
mods.pickuplimits.PickupLimit.simplePickupLimit("allPotions", 6, "You cannot carry any more potions.", 
    <minecraft:potion>, 
    <minecraft:splash_potion>, 
    <minecraft:lingering_potion>
);

//Only 2 of the 6 potions can be healing potions.
mods.pickuplimits.PickupLimit.simplePickupLimit("healingPotions", 2, "You cannot carry any more healing potions.",
    //Instant Healing
    <minecraft:potion>.withTag({Potion: "minecraft:healing"}),
    <minecraft:potion>.withTag({Potion: "minecraft:strong_healing"}),
    <minecraft:splash_potion>.withTag({Potion: "minecraft:healing"}),
    <minecraft:splash_potion>.withTag({Potion: "minecraft:strong_healing"}),
    <minecraft:lingering_potion>.withTag({Potion: "minecraft:healing"}),
    <minecraft:lingering_potion>.withTag({Potion: "minecraft:strong_healing"}),
    
    //Regeneration
    <minecraft:potion>.withTag({Potion: "minecraft:regeneration"}),
    <minecraft:potion>.withTag({Potion: "minecraft:strong_regeneration"}),
    <minecraft:potion>.withTag({Potion: "minecraft:long_regeneration"}),
    <minecraft:splash_potion>.withTag({Potion: "minecraft:regeneration"}),
    <minecraft:splash_potion>.withTag({Potion: "minecraft:strong_regeneration"}),
    <minecraft:splash_potion>.withTag({Potion: "minecraft:long_regeneration"}),
    <minecraft:lingering_potion>.withTag({Potion: "minecraft:regeneration"}),
    <minecraft:lingering_potion>.withTag({Potion: "minecraft:strong_regeneration"}),
    <minecraft:lingering_potion>.withTag({Potion: "minecraft:long_regeneration"})
);
```
### GroovyScript
```groovy
//The player is only allowed to carry 6 potions at once. This incluces normal, splash and lingering potions.
mods.pickuplimits.PickupLimit.simplePickupLimit("allPotions", 6, "You cannot carry any more potions.", 
    item('minecraft:potion'), 
    item('minecraft:splash_potion'), 
    item('minecraft:lingering_potion')
)

//Only 2 of the 6 potions can be healing potions.
mods.pickuplimits.PickupLimit.simplePickupLimit("healingPotions", 2, "You cannot carry any more healing potions.",
    //Instant Healing
    item('minecraft:potion').withNbt({Potion: "minecraft:healing"}),
    item('minecraft:potion').withNbt({Potion: "minecraft:strong_healing"}),
    item('minecraft:splash_potion').withNbt({Potion: "minecraft:healing"}),
    item('minecraft:splash_potion').withNbt({Potion: "minecraft:strong_healing"}),
    item('minecraft:lingering_potion').withNbt({Potion: "minecraft:healing"}),
    item('minecraft:lingering_potion').withNbt({Potion: "minecraft:strong_healing"}),
    
    //Regeneration
    item('minecraft:potion').withNbt({Potion: "minecraft:regeneration"}),
    item('minecraft:potion').withNbt({Potion: "minecraft:strong_regeneration"}),
    item('minecraft:potion').withNbt({Potion: "minecraft:long_regeneration"}),
    item('minecraft:splash_potion').withNbt({Potion: "minecraft:regeneration"}),
    item('minecraft:splash_potion').withNbt({Potion: "minecraft:strong_regeneration"}),
    item('minecraft:splash_potion').withNbt({Potion: "minecraft:long_regeneration"}),
    item('minecraft:lingering_potion').withNbt({Potion: "minecraft:regeneration"}),
    item('minecraft:lingering_potion').withNbt({Potion: "minecraft:strong_regeneration"}),
    item('minecraft:lingering_potion').withNbt({Potion: "minecraft:long_regeneration"})
)
```
