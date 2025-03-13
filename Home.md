# Description #

Pickup Limits is a utility mod that allows modpack makers to define custom "limit groups" that specify how much of any item, or items, players can hold or equip at any given time. These groups can be mixed and matched to create highly customized and interweaving interactions. Currently, there two types of limit groups, [Pickup Limits](https://github.com/Invadermonky/PickupLimits/wiki/Pickup-Limits) and [Equipment Limits](https://github.com/Invadermonky/PickupLimits/wiki/Equipment-Limits). 

Pickup Limits are limit groups focused on how many items are stored in a player's inventory. These limits can be used to control the maximum number of items players can hold at a time and prevent players from pickup items that exceed this items players can pick up.

Equipment Limits are limit groups focused on currently equipped items. These limits can be used to control the relative power of players by restricting enchants or armor types.

This mod also includes a configuration-based [Item Lifetime Tweaks](https://github.com/Invadermonky/PickupLimits/wiki/Item-Lifetime-Tweaks) module, allowing modpack makers to specify the lifetime, or duration, before items dropped into the world despawn.

# Integrations #

## [Baubles](https://www.curseforge.com/minecraft/mc-mods/baubles) ##
Pickup Limits includes native Baubles support, allowing equipped baubles to modify or add to pickup group limits.

## [Craftweaker](https://www.curseforge.com/minecraft/mc-mods/crafttweaker) ##
Pickup Limits features a robust Crafttweaker integration, allowing the creation of highly customized limit groups to fit your modpack. You can read more about the different creation methods on this wiki.

Pickup Limits also supports script reloading if [Zen Utils](https://www.curseforge.com/minecraft/mc-mods/zenutil) is installed. Be sure to add the ```#reloadable``` preprosessor to your script files!

## [Game Stages](https://www.curseforge.com/minecraft/mc-mods/game-stages) ##
Pickup Limits includes Game Stages support, allowing you to customize limit group behavior depending on player stage.

## [GroovyScript](https://www.curseforge.com/minecraft/mc-mods/groovyscript) ##
Pickup Limits includes native GroovyScript integration. You can read more about the different limit creation methods on this wiki.