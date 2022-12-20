# Overview
At their core, Entities are containers containing [Components](https://github.com/Russian-Dude/exECS/wiki/Component). However, in exECS Entities are just integer values that represent an index of that Entity inside the [World](https://github.com/Russian-Dude/exECS/wiki/World). `Entity` class is a wrapper around id used to operate with Entities in a declarative way. Being a value class Entities will be converted to pure integer values at compile time. Methods of Entity are accessible from the contexts of [System](https://github.com/Russian-Dude/exECS/wiki/System) and SingletonEntity. If the [exECS compiler plugin](https://github.com/Russian-Dude/execs-plugin) is enabled, calls to Entity methods from this context will be replaced with significantly more performant generated calls at compile time. However, if there is a **real** need to call those methods outside of this context, similar methods can be called from any place with the use of the `EntityUnoptimizedMethods` object. Note, that these calls will not be optimized with the compiler plugin.

The Entity id is guaranteed to remain constant only during the execution of the `World.act()` method and may change after the execution is completed. Thus, reference to the Entity instance obtained during the `World.act()` method execution should not be used at the time of the next `World.act()` execution. It is safe to pass an Entity reference with an [Events](https://github.com/Russian-Dude/exECS/wiki/Event) because queued Events will be fired during the same `World.act()` method execution they were queued. To store an Entity for a longer time an instance of a [Unique Component](https://github.com/Russian-Dude/exECS/wiki/Component#unique-components) or [RichComponent](https://github.com/Russian-Dude/exECS/wiki/Component#rich-components) plugged into an Entity can be used as it tracks the actual id of the Entity it is plugged into.

Do not pass Entity between [Worlds](https://github.com/Russian-Dude/exECS/wiki/World) because Entity is just an int value and represents different entities in different [Worlds](https://github.com/Russian-Dude/exECS/wiki/World).

Since `Entity` is a value class, prefer to use it as non-nullable to avoid boxing. `Entity.NO_ENTITY` is recommended to be used instead of a null.

# Singleton Entity
Singleton Entity is an Entity that keeps its id constant so it can be referenced safely, it caches plugged [Components](https://github.com/Russian-Dude/exECS/wiki/Component) so they can be accessed independently from the [World](https://github.com/Russian-Dude/exECS/wiki/World), and it can have its own logic and/or extra properties (prefer to keep any logic in [Systems](https://github.com/Russian-Dude/exECS/wiki/System) anyway). [Worlds](https://github.com/Russian-Dude/exECS/wiki/World) can have only one instance of each Singleton Entity subtype, and every instance of Singleton Entity can only be plugged into one [World](https://github.com/Russian-Dude/exECS/wiki/World) instance.

To create your own Singleton Entity, extend the `SingletonEntity` abstract class.

To add your SingletonEntity to the [World](https://github.com/Russian-Dude/exECS/wiki/World) call `addSingletonEntity`

To get an instance of the required Singleton Entity subtype from the [World](https://github.com/Russian-Dude/exECS/wiki/World), call `getEntitySingleton`. Calls to this method from the `System` and `SingletonEntity` contexts will be [optimized](https://github.com/Russian-Dude/execs-plugin/wiki/WorldAccessor-optimizations#getsystem-and-getsingletonentity) by the exECS compiler plugin.

# Creating a new Entity

To create a new Entity, call one of the following methods in the context of `World`, `System`, or `SingletonEntity`:
|                                                                                                 |                                                                                        |
|-------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|
| `createEntity(vararg components: Component)` or `createEntity(components: Iterable<Component>)` | Creates new Entity with provided Components                                            |
| `createEntitiesWithSameComponents(amount: Int, vararg components: Component)`                   | Creates specified amount of Entities that will share provided Components               |
| `createEntities(amount: Int, vararg components: (Int) -> Component)`                            | Creates specified amount of Entities with Components created by provided supplier functions |
| `createEntity(entityBlueprint: EntityBlueprint<T>)`                                             | Creates new Entity from provided Entity Blueprint                                      |
| `createEntity(entityBlueprint: EntityBlueprint<T>, configuration: T.() -> Unit )`               | Creates new Entity from provided customized Blueprint                                   |


For each added Entity, `EntityAddedEvent` will be queued.

# Removing an entity
To remove the Entity from the World, call `entity.remove()`. `EntityRemovedEvent` will be queued.

# Component-related methods

All code examples below assume that this custom [Component](https://github.com/Russian-Dude/exECS/wiki/Component) is being used: `class PositionComponent(var x: Int = 0, var y: Int = 0) : Component, Poolable`

### Get Component

Get [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of the required type or null if it is not present:

* `entity.getComponent<PositionComponent>()`
* `entity<PositionComponent>()`
* `entity.getComponent(PositionComponent::class)`
* `entity[PositionComponent::class]`

### Add Component
Add [Component](https://github.com/Russian-Dude/exECS/wiki/Component) to the Entity (it will replace a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of the same type if present):
* `entity.addComponent(PositionComponent())`
* `entity += PositionComponent()`

Obtain [Component](https://github.com/Russian-Dude/exECS/wiki/Component) from the [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool) and add it to the Entity (it will replace a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of the same type if present):
* `entity.addComponent<PositionComponent>()`

Obtain [Component](https://github.com/Russian-Dude/exECS/wiki/Component) from the [default Pool](https://github.com/Russian-Dude/exECS/wiki/Poolable#default-pool), customize it and add it to the Entity (it will replace a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of the same type if present):
* `entity.addComponent<PositionComponent> { x = 5; y = 5 }`

For each added Component, `ComponentAddedEvent` will be queued.

### Remove Component

Remove [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of the required type or do nothing if it is not present:
* `entity.removeComponent<PositionComponent>()`
* `entity.removeComponent(PositionComponent::class)`
* `entity -= PositionComponent::class`

For each removed Component, `ComponentRemovedEvent` will be queued.

### Has Component

Check if Entity contains a [Component](https://github.com/Russian-Dude/exECS/wiki/Component) of required type:
* `entity.hasComponent<PositionComponent>()`
* `entity.hasComponent(PositionComponent::class)`
* `PositionComponent::class in entity`


# Parent-child relations

Each Entity can have any number of child Entities, and each Entity can have one Entity as a parent. When the parent Entity is deleted, all child Entities will also be deleted. `ChildEntityAddedEvent` will be queued when an Entity becomes a child of another Entity. `ChildEntityRemovedEvent` will be queued when an Entity is removed from the parent Entity.

* `entity.addChild(entity: Entity)` - Adds an Entity as a child. If adding Entity is already a child of another Entity, it will change its parent
* `entity.removeChild(entity: Entity)` - Removes child Entity if it is a child of this Entity
* `entity.removeFromParent()` - Removes Entity from its parent if this Entity is a child
* `entity.parent` - parent Entity of this Entity or `Entity.NO_ENTITY` if it does not have a parent
* `entity.children` - child Entities of this Entity


# Blueprints

Blueprints can be used to create predefined Components compositions with optional parent-child relations between Entities created using Blueprints. Entities then can be created from Blueprints: `createEntity(myBlueprint)`. To create a new EntityBlueprint, a function that will be used to create an Entity must be passed to the builder.

```kotlin
val myBlueprint = EntityBlueprint {

    // Entity will be created with new MyComponent
    withComponent(MyComponent())

    // Entity will be created with obtained from the default Pool
    // and configured MyPoolableComponent
    withComponent<MyPoolableComponent> { value = 717 }

}
```

To specify child Entities:

```kotlin
val myBlueprint = EntityBlueprint {

    /* Specify components */

    // An Entity will be created from the myAnotherBlueprint and added as a child
    myAnotherBlueprint()

    // Another Entity created from myAnotherBlueprint will be created and added as a child,
    // with additionally added MyPoolableComponent. If myAnotherBluerint already specifies
    // a Component with the same type, it will be overridden.
    myAnotherBlueprint {
        withComponent<MyPoolableComponent>()

        // The hierarchy of Blueprints can be of any depth
        myAnotherBlueprint2()
    }

    // Same as above. Can be used when the only change to the child Blueprint is the one added component
    myAnotherBlueprint.withComponent<MyPoolableComponent>()

}
```

Sometimes it is necessary to provide some extra configuration to the Entity that will be created from the Blueprint. For this purpose create a new class, extended from the `EntityBlueprintConfiguration` and specify it in the generic while creating the Blueprint. Configuration can be accessed while creating an Entity as a function argument. It is recommended for Configuration to be Poolable, but this is not necessary.

```kotlin
class TextComponent(var value: String = "") : Component, Poolable

class LabelBPConfig(var text: String = "") : EntityBlueprintConfiguration(), Poolable

val labelBP = EntityBlueprint<LabelBPConfig> {

    withComponent<PositionComponent>()
    withComponent(UIComponent)
    withComponent<TextComponent> { value = it.text }

}

// Somewhere inside System
createEntity(labelBP) { text = "some text" }
```

Configuration can be passed to the children. Note, that function provided to the Blueprint will be executed every Entity creation (not on Blueprint creation):

```kotlin
class TextListBPConfig(val list: List<String> = listOf()) : EntityBlueprintConfiguration(), Poolable

val textListBP = EntityBlueprint<TextListBPConfig> {

    withComponent(UIComponent)

    for (s in it.list) {
        labelBP.withConfig { text = s }
    }

    // Will print the message every time an Entity is created from the textListBP
    println("Useless print call")
}

// Somewhere inside System
createEntity(textListBP) { list = listOf("One", "Two", "Three") }
```