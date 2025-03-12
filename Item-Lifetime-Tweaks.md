# Item Lifetimes #
Pickup Limit includes configuration-based a Item Lifetime tweaks module. This feature is disabled by default but can be enabled to modify the lifetime of any item dropped into the world. These lifetimes can be set on a global or per-item basis.

All settings can be found inside `pickuplimit.cfg` within the `/config/` folder. Item lifetime values can be modified in-game via the configuration menu and will sync without requiring a restart.
<br><br>

---
## Configuration ##

| Setting | Default | Description |
|:---: | :---: | --- |
| `enable` | `false` | Enables the item lifetime features of this mod. |
| `globalItemLifetimes` | 6000 | Sets the global item lifetime before dropped items despawn (in ticks). |
| `itemLifetimeOverrides` | | Defines individual item lifetime overrides. |

### Item Lifetime Overrides ###
Item lifetime overrides configuration is a complex string parser that allows users to specify lifetimes for specific items based on item, metadata, and even tag data. Values can range from 0 (instantly despawning) to 32767 (~27 hours). Setting the lifetime to -32768 will prevent the item from despawning at all.

#### Item Lifetime Override Format: #### 
`modid:itemid:[meta][{nbtdata}]=lifetime` (meta and nbtdata are optional)

```
minecraft:stone=20
minecraft:stone:0=20
minecraft:stone{\"tagkey\":\"tagdata\"}=20
minecraft:stone:0{\"tagkey\":\"tagdata\"}=20"
```

### Examples ###
Stone, granite, andesite, and diorite will all despawn in 200 ticks (10 seconds).
```
minecraft:stone=200
```

Only granite will despawn in 200 ticks (10 seconds).
```
minecraft:stone:1=200
```

Healing Potions will despawn in 200 ticks (10 seconds).
```
minecraft:potion{Potion:"minecraft:healing"}=200
minecraft:potion{Potion:"minecraft:strong_healing"}=200
```

Nether Stars will never despawn.
```
minecraft:nether_star=-32768
```