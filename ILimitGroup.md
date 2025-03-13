# ILimitGroup #

The ILimitGroup is an interface used to retrieve basic limit group information.

<br>

| Method | ZenGetter | Description |
| :----: | :-------: | ----------- |
| `getName()` | name | Retrieves the name of the limit group. |
| `getMessage()` | message | Retrieves the message that will be sent if an item is dropped or unequipped. |
| `getLimit()` | limit | Retrieves the current group limit. This limit includes any adjustments made from game stages and armor/bauble adjustments. |
| `getStackLimitValue(IItemStack/ItemStack)` | | Returns the default limit group calculated item value. |