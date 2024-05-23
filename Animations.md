Animations are a simple system, making it easier to modify an object over a certain period of time. Animations work by issuing a new task in the bukkit scheduler, and then triggering a function inside the animation, with the reference to the animated object. 

## Building

To build an animation you can use the [animation](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory.builder/animation.html), or [endlessAnimation](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory.builder/endless-animation.html?query=fun%20%3CT%3E%20endlessAnimation(interval:%20Long,%20unit:%20TimeUnit,%20init:%20AnimationImpl%3CT%3E.()%20-%3E%20Unit):%20Animation%3CT%3E) builder methods like the following:
```kotlin
val animation = animation<KInventory>(10, 1, TimeUnit.SECONDS) {
    onAnimationFrame {

    }
}
```
> This will generate an animation, which executed the function 10 times, each time with a 1 second delay.
> If directly used in a class which supports animations, the generic typings are not required.

The [onAnimationFrame](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.animation/-animation/on-animation-frame.html?query=abstract%20fun%20onAnimationFrame(listener:%20T.(index:%20Int)%20-%3E%20Unit)) method, will be invoked after each given timeUnit period, until the given frames are reached.

If you want the animation to start instantly, without the initial delay, use the [startInstant](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.animation/-animation/start-instant.html) property inside the animation.

> Endless animations will never stop, unless stopped by the method. 

## Animate KIA classes 

The current classes in KIA which can be animated are the following:
- [KInventory](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory/-k-inventory/index.html?query=interface%20KInventory%20:%20Identifiable%3CUUID%3E%20,%20Animatable%3CKInventory%3E%20,%20InventoryContentContainer)
- [KPage](https://staticfx.github.io/KIA/-k-i-a/de.staticred.kia.inventory/-k-page/index.html?query=interface%20KPage%20:%20Animatable%3CKPage%3E%20,%20InventoryContentContainer)