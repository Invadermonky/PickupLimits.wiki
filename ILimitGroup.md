# ILimitGroup #

The ILimitGroup is an interface used to retrieve basic limit group information.

<br>

|                     Method                     | ZenMethod | Description                                                                                                                       |
|:----------------------------------------------:|:---------:|-----------------------------------------------------------------------------------------------------------------------------------|
|                  `getName()`                   |   name    | Retrieves the name of the limit group.                                                                                            |
|              `getLimitMessage()`               |  message  | Retrieves the message that will be sent if an item is dropped or unequipped.                                                      |
|           `setLimitMessage(String)`            |  message  | Allows temporarily changing the limit group pickup message.                                                                       |
|                `getInvCount()`                 |   count   | Retrieves the current running inventory count total. When this value exceeds the `getLimit()` value, the drop logic will run.     |
|               `setInvCount(int)`               |   count   | Allows changing the current inventory count. When this value exceeds the `getLimit()` value, the drop logic will run.             |
|                  `getLimit()`                  |   limit   | Retrieves the current group limit. This limit includes any adjustments made from game stages and/or player equipment and effects. |
| `getDefaultLimitValue(IItemStacks/ItemStacks)` |           | Returns the default limit group calculated item value.                                                                            |

> [!IMPORTANT]
> ZenMethod refers to ZenGetters and ZenSetters. If a method within this table does not include the "set" method for that value, it cannot be modified.