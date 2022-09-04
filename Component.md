# Overview
Components are classes that hold some data about an [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) they plugged into.

To create your own component, implement the `Component` interface.

Ideally, components should not have any behavior and be used only as data storages or tags.
In exECS, one Component can be shared between any number of Entities (except for the UniqueComponent).
In exECS Component is implemented as an interface in order not to restrict its use with other classes,
allowing this interface to be combined with classes from other libraries and frameworks if necessary.

See also: 
* [Component related Entity methods](https://github.com/Russian-Dude/exECS/wiki/Entity#component-related-methods)
* [Subscribing to Component compositions](https://github.com/Russian-Dude/exECS/wiki/System#subscribing-to-component-compositions)
* [ComponentAddedEvent and ComponentRemovedEvent](https://github.com/Russian-Dude/exECS/wiki/Event#default-events)

# Immutable Components
Immutable Components can be marked with the `ImmutableComponent` interface. An instance of Immutable Component can be passed to the [System](https://github.com/Russian-Dude/exECS/wiki/System) aspect. With this, the [System](https://github.com/Russian-Dude/exECS/wiki/System) will check [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) not only for the Component type but also for the equality of the Component with the specified instance. Enums are suited well to be Immutable Components.
```kotlin
enum class Color : ImmutableComponent { RED, GREEN, BLUE }

// System will iterate over Entities that have a Component with the type Color
class MySystem : IterableActingSystem(only = Color::class) { /* ... */ }

// System will iterate over Entities that have a Component with the type Color and this Component equals Color.RED
class MySystem : IterableActingSystem(only = Color.RED) { /* ... */ }
```

# Unique Components
Unique Components are Components, that know into which [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) they are plugged.
Unlike any other Component, they can only be plugged into one [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity).
To create your own Unique Component, implement the `UniqueComponent` interface. Component must not implement `UniqueComponent` and `RichComponent` at the same time.

Unique Component methods and properties:
|||
|----------------------|-------------------------------------------------------------------------------------------|
| `entityId`           | Id of the Entity this component is plugged into. -1 if there is no Entity.                |
| `isInsideEntity`     | Is this Component plugged into any Entity.                                                |
| `getEntity()`        | Returns Entity this component is plugged into, or Entity.NO_ENTITY if there is no Entity. |
| `getEntityOrThrow()` | Returns Entity this component is plugged into, or throw if there is no Entity.            |

# Rich Components
Rich Components are Components, that know into which [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) they are plugged. To create your own Rich Component, implement the `RichComponent` interface. To get the [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) into which Rich Component is plugged use `insideEntitiesSet` property. Component must not implement `UniqueComponent` and `RichComponent` at the same time.

# Observable Components
Observable Components are Components, that can notify about their data changes. When change occurs `ComponentChangedEvent` will be queued. Condition of Observable Component can be used in System aspect.

## Creating Observable Component
To create your own Observable Component, implement the `ObservableComponent` interface and specify the generic type of the `ComponentChange` this Component will produce. To create your own type of Component change, create a class that implements `ComponentChange` interface. `componentChanged` method should be called when it is considered that the Component was changed.

```kotlin
class NameChange(val oldName: String, val newName: String) : ComponentChange

class NameComponent(initial: String) : ObservableComponent<NameChange> {
    
    var name: String = initial
        set(value) {
            val oldValue = field
            field = value
            componentChanged(NameChange(oldValue, value))
        }
    
}
```

If the Component holds only one property that needs to be observed, one of the following classes can be used instead:
* `ObservableValueComponent`
* `ObservableByteComponent`
* `ObservableShortComponent`
* `ObservableIntComponent`
* `ObservableLongComponent`
* `ObservableFloatComponent`
* `ObservableDoubleComponent`

Using any of these classes there is no need to create a custom `ComponentChange` and call `componentChanged`. With the usage of `ObservableValueComponent`, all the code in the above example can be refactored to one line:
```kotlin
class NameComponent(initial: String) : ObservableValueComponent<String>(initial)
```

## Tracking Observable Component changes

To track changes in Observable Component, the [System](https://github.com/Russian-Dude/exECS/wiki/System) can subscribe to the `ComponentChangedEvent` with a specified Component type.
```kotlin
class MySystem : EventSystem<ComponentChangedEvent<MyObservableComponent>>() { /* ... */ }
```

## Subscribing to the Observable Component state

The condition of the Observable Component can be passed to the [System](https://github.com/Russian-Dude/exECS/wiki/System) aspect. With this, the [System](https://github.com/Russian-Dude/exECS/wiki/System) will check [Entity](https://github.com/Russian-Dude/exECS/wiki/Entity) not only for the Component type but also will test the Component with the specified predicate. To perform this test, the Entity into which the Component is plugged must be known, so it must implement either `UniqueComponent` or `RichComponent`. To create the condition either create a class that implements `ComponentCondition` or use the following syntax when specifying the System aspect: `MyObservableComponent::class { someValue > 717 }`

Example:

By implementing the `ComponentCondition`
```kotlin
class ScoreComponent : ObservableIntComponent(), UniqueComponent

object PositiveScoreCondition : ComponentCondition<ScoreComponent> {

    override val componentClass: KClass<ScoreComponent> = ScoreComponent::class
    
    override val predicate: ScoreComponent.() -> Boolean = { value > 0 }
}

class MySystem : IterableActingSystem(only = PositiveScoreCondition) { /* ... */ }
```
By specifying the condition on System creation:
```kotlin
class ScoreComponent : ObservableIntComponent(), UniqueComponent

class MySystem : IterableActingSystem(only = ScoreComponent::class { value > 0 }) { /* ... */ }
```


# Primitive Components

For every primitive number type there is a primitive Component class that wrapped this value:
* ByteComponent
* ShortComponent
* IntComponent
* LongComponent
* FloatComponent
* DoubleComponent

Those Component types are just sugar, allowing to call simple math operators directly on Components.

Example: 
```kotlin
myComponent += 717 // math operators with primitives
myComponent /= myAnotherComponent // math operators with another primitive components
maxOf(myComponent, myAnotherComponent) // comparable by value
0..myComponent // creating ranges
```

# Poolable Components

Just like any other class, Components can be [Poolable](https://github.com/Russian-Dude/exECS/wiki/Poolable). There is also the `PoolableComponent` interface that combines both `Component` and `Poolable` interfaces and additionally has the `insideEntities` property which counts how many [Entities](https://github.com/Russian-Dude/exECS/wiki/Entity) a Component is currently plugged into. If the [exECS compiler plugin](https://github.com/Russian-Dude/execs-plugin) is enabled, Components implementing `Poolable` will also implement `PoolableComponent`. If the compiler plugin is not enabled exECS will still count the Entities amount.

ExECS will automatically return Poolable Components to a Pool as soon as they are removed from an Entity and not plugged into any other Entity. This behaviour can be changed by specifying `world.configuration.autoReturnPoolableComponentsToPool` property.

Poolable Component can be added to an Entity directly from the default Pool using `entity.addComponent<MyPoolableComponent>()`