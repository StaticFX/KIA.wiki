KPages are an implementation of the [InventoryContentContainer](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory/-inventory-content-container/index.html?query=interface%20InventoryContentContainer) and can currently only be used inside the [KPageInventory](https://github.com/StaticFX/KIA/wiki/KPageInventory).

KPages serve the use to hold items in the current page, and easily be swapped out by another page, without losing their content. 

## Building pages

The main builder for pages looks like the following: 
```kotlin
val page = kPage {
  // your config
}
```

When building pages inside a [KPageInventory](https://github.com/StaticFX/KIA/wiki/KPageInventory) you can also use the inbuilt [functions](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory/-k-page-inventory/index.html?query=interface%20KPageInventory%20:%20KInventory#-1791491341%2FFunctions%2F769193423).

## Configuring pages

Because a page is also a InventoryContentContainer, you can configure them almost in the same way as a traditional inventory. To get a better understanding, take a look at the provided [functions](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory/-inventory-content-container/index.html?query=interface%20InventoryContentContainer).

> Items, and rows will always be placed relative to the page starting and end index, which will be influenced by the page header and footer. To write into the header you can use a negative slot for now. In a future release this will be changed!

### Animations

Pages such as inventories also support openingAnimations or any kind of saved animation for it, to learn more look at [here](https://github.com/StaticFX/KIA/wiki/Animations).

> Be careful when using animation and swapping pages, this can cause unwanted behaviour. To stop this from happening, use the [setItemsClickableWhileAnimating()](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory/-k-inventory/set-items-clickable-while-animating.html?query=abstract%20fun%20setItemsClickableWhileAnimating(value:%20Boolean)) method in the parent inventory.

## Controlling pagination

To add functionality to the pages, to actually allow for dynamic pagination, you can use the kPageController class. This can currently either be set as the page footer, or page header. 

### Building controllers

To build a controller you can use the [kPageController](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory.builder/k-page-controller.html?query=fun%20kPageController(init:%20KPageController.()%20-%3E%20Unit):%20KPageController) function:


```kotlin
val controller = kPageController {
    nextBtn = kItem(Material.OAK_SIGN) {
        setDisplayName(Component.text("Next"))
    }
    previousBtn = kItem(Material.OAK_SIGN) {
        setDisplayName(Component.text("Previous"))
    }

    builder = { nextBtn, previousBtn, _ -> kRow {
        setItem(3, nextBtn!!)
        setItem(6, previousBtn!!)
    }}
}
```

To build a controller you need to provide the builder method. Into this function the nextBtn, previousBtn and placeholderItem attribute of the controller will be passed. You need to return a kRow which will then be placed at either the footer or header of the page. 

> KIA will automatically add the required functionality to the buttons to handle paginations, when using the default builders.

### Setting controllers

Using the controller from the example above, you can set a controller inside a page by setting the footer and header of a page:

```kotlin
val page = kPage {
    header = controller
}
```



