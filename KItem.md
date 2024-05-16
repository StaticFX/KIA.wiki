# KItem

KItems are a wrapper calls for the default ItemStack in bukkit, giving some more utility functions and most importantly are saved using NBT Data.

To create a new item you can use the kItem builder method like the following:
```kotlin
val item = kItem(Material.PAPER, 1) {}
```
> Each item, if its not an air item, will be given a UUID, to easily identify it when clicked inside an inventory, using NBT Data

KIA provides some util functions, so you don't have to access the itemmeta, as often. The most common methods should be covered by using:
- [setDisplayName()](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory.item/-k-item/set-display-name.html?query=abstract%20fun%20setDisplayName(name:%20Component))
- [setItemLore()](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory.item/-k-item/set-item-lore.html?query=abstract%20fun%20setItemLore(lore:%20List%3CComponent%3E))
- [enchant()](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory.item/-k-item/enchant.html?query=abstract%20fun%20enchant(enchantment:%20Enchantment,%20level:%20Int))


## Event listeners

To listen to the event 
