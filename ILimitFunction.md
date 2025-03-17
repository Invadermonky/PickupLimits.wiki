# ILimitFunction #

The ILimitFunction is an interface that grants access to a number of objects used in the calculation of item limit values, allowing players to manually handle item limit value calculations.

> [!IMPORTANT]
> This function **MUST** return an Integer value.

> [!WARNING]
> The ILimitFunction overwrites all other limit calculation behavior. If you want to use default group behavior, be sure to return the ```getDefaultLimitValue``` pulled from the group parameter.

```groovy
return group.getDefaultLimitValue(stack);
```

| Parameter | Description                                                                                                                                                                                      |
|:---------:|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
|  player   | The [IPlayer](https://docs.blamejared.com/1.12/en/Vanilla/Players/IPlayer/)/EntityPlayer being queried                                                                                           |
|   stack   | The [IItemStack](https://docs.blamejared.com/1.12/en/Vanilla/Items/IItemStack/)/[ItemStack](https://cleanroommc.com/groovy-script/minecraft/vanilla_object_mappers#itemstack) item being queried |
|   group   | The [ILimitGroup](https://github.com/Invadermonky/PickupLimits/wiki/ILimitGroup) object                                                                                                          |


#### Crafttweaker ####
```zenscript
/*
function(player as IPlayer, stack as IItemStack, group as ILimitGroup) {
    //Do stuff
    return 0; //Return integer value
}
*/
function(player, stack, group) {
    return group.getDefaultLimitValue(stack);
}
```

#### GroovyScript ####
```groovy
/*
(EntityPlayer player, ItemStack stack, ILimitGroup group) -> {
    //Do stuff
    return 0 //Return integer value
}
*/
(player, stack, group) -> {
    return group.getDefaultLimitValue(stack)
}
```